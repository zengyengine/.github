# Shared Zengy CI

Use the immutable commit of package-ci.yml in each official package caller.
The caller owns its triggers and concurrency: PRs use Linux Debug; main pushes
and manual runs use Windows x64, Linux x64 and macOS ARM64 with Debug and
ReleaseSafe. Both modes verify source-only configuration. Full mode groups
both optimization builds into one runner per platform to reuse toolchain
and dependency setup. It is not guaranteed to reduce wall time for cold builds.

Do not treat standalone package tests as official SDK ecosystem approval.
The engine and registry must still validate an exact coordinated candidate.
No publication or dependency rewriting is performed by this workflow.
The old migration workflows are historical and must not be invoked as
normal CI. Keep previously released tags and pins immutable.

For engine CI, see the engine's CI.md and RELEASING.md.
