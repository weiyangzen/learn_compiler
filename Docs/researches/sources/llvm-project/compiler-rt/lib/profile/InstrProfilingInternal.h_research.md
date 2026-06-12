# Research: sources/llvm-project/compiler-rt/lib/profile/InstrProfilingInternal.h

## Purpose
This internal header declares helper interfaces shared across the profile runtime implementation. It covers raw-profile buffer internals, writer callbacks, buffered IO, value-profile reading/merging hooks, dump state, binary IDs, and runtime globals.

## Important APIs/Data Structures
Important structures are `ProfDataIOVec`, `ProfDataWriter`, `ProfBufferIO`, and `VPDataReaderType`. Important declarations include `lprofWriteData`, `lprofWriteDataImpl`, `lprofBufferWriter`, `lprofCreateBufferIO`, `lprofBufferIOWrite`, `lprofBufferIOFlush`, `lprofMergeValueProfData`, `lprofGetVPDataReader`, `lprofGetLoadModuleSignature`, `lprofProfileDumped`, `lprofSetProfileDumped`, `__llvm_write_binary_ids`, and `lprofWriteOneBinaryId`.

## Control Flow
The header enables a generic writer pipeline: callers build a `ProfDataWriter`, profile sections are serialized as `ProfDataIOVec` arrays, optional value-profile readers stream value data, and binary IDs can be added before profile payloads.

## Dependencies
It includes `<stddef.h>` and `InstrProfiling.h`. Several declared functions are implemented in files not in this work item, such as `InstrProfilingWriter.c` and `InstrProfilingValue.c`, while many others are implemented in the listed profile files.

## Integration Points
All profile output paths converge on this internal contract: file writing, buffer writing, Fuchsia VMO writing, and merge support. It is the glue between public APIs and lower-level platform utilities.

## Risks
Because this is an internal ABI across many C files, signature or struct-layout changes have broad blast radius. Callback return conventions use integer error values and need consistent interpretation by all writers.

## Test/Build Signals
Build success across profile runtime sources is the main signal. Runtime signals include correct writer behavior for file, buffer, and platform-specific backends.
