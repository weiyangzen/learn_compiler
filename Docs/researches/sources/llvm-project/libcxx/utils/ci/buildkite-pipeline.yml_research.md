# Research: sources/llvm-project/libcxx/utils/ci/buildkite-pipeline.yml

## Purpose
Defines libc++ pre-commit Buildkite CI jobs and shared artifact/retry policy.

## Important APIs/Data Structures
YAML anchor _common, grouped steps for ARM, AIX, FreeBSD, Android, labels, commands invoking libcxx/utils/ci/run-buildbot, env CC/CXX, agents queues/tags, artifact_paths.

## Control Flow
Buildkite expands grouped steps, applies common timeout/retry/artifacts, and runs run-buildbot with a builder name on matching agents.

## Dependencies
Depends on Buildkite, configured agent queues, run-buildbot, compilers specified in env, and platform infrastructure.

## Integration Points
This is the main CI matrix entry consumed by buildkite-pipeline-trigger.sh.

## Risks
YAML should remain logic-free per file comment; real logic belongs in scripts. Agent labels and compiler paths can drift from infrastructure.

## Test/Build Signals
Signals are Buildkite job scheduling, artifacts such as test-results.xml and logs, and run-buildbot exit status.
