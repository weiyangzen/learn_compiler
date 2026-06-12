# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_arm.h

## Purpose
Declares the ARM POSIX ELF core register context.

## Important APIs and Data Structures
`RegisterContextCorePOSIX_arm` derives from `RegisterContextPOSIX_arm`. It declares read/write register APIs, whole-register serialization stubs, single-step stub, protected GPR/FPR read/write hooks, and private `m_gpr_buffer`, `m_gpr`, and `m_fpr` storage.

## Control flow
The class wraps immutable core-file note data in LLDB data extractors and serves register reads from those buffers.

## Dependencies
It depends on process utility ARM register context/info classes, ELF-core register utilities, `DataBufferHeap`, and `DataExtractor`.

## Integration points
ELF-core thread construction uses this class for ARM core files. `RegisterUtilities` supplies architecture/OS note lookup for FPR data.

## Risks
The context is intentionally read-only, so generic code must not expect register writes or hardware stepping to work. Buffer lifetime is handled by shared data buffers for GPRs but FPR data is just a `DataExtractor` returned from note lookup.

## Test/Build Signals
Builds should validate override signatures. ARM core tests should verify read-only behavior and register values.
