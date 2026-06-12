# Research: sources/linux/tools/perf/jvmti/jvmti_agent.h

## Purpose

`jvmti_agent.h` declares the jitdump writer interface used by perf's JVMTI agent and defines the source-line record type passed from JVMTI callbacks to the writer.

## Important APIs/Data Structures

- `jvmti_line_info_t` contains `pc`, `line_number`, `discrim`, and `jmethodID methodID`.
- `jvmti_open()` returns an opaque agent handle, implemented as a `FILE *` in `jvmti_agent.c`.
- `jvmti_close(void *agent)` finalizes and closes the jitdump stream.
- `jvmti_write_code()` emits one JIT code-load record.
- `jvmti_write_debug_info()` emits source-line debug info for generated code.
- The declarations are wrapped in `extern "C"` for C++ callers.

## Control Flow

The header itself has no runtime flow. Users open an agent handle, write code/debug records as JVM compilation events arrive, and close the handle during agent unload.

## Dependencies

- Includes `sys/types.h`, `stdint.h`, and `jvmti.h`.
- Depends on JVMTI `jmethodID` being available.
- Implemented by `jvmti_agent.c` and used by `libjvmti.c`.

## Integration Points

- Bridges JVMTI callbacks with perf jitdump file writing.
- Exposes a small opaque-handle API so `libjvmti.c` does not need to know the jitdump file internals.
- C++ guards allow use from C++ JVM agent code if needed.

## Risks

- The closing include guard comment says `__JVMTI_H__`, which does not match the actual guard `__JVMTI_AGENT_H__`; it is harmless but confusing.
- The opaque `void *agent` contract is not type-safe.
- Callers must pass stable symbol names, code pointers, and file-name arrays for the duration of each write call.

## Test/Build Signals

- A JVMTI-enabled build should compile both `jvmti_agent.c` and `libjvmti.c` against this header.
- Link failures indicate missing implementations for the declared functions.
- Runtime validation comes from jitdump records appearing when Java JIT events fire.
