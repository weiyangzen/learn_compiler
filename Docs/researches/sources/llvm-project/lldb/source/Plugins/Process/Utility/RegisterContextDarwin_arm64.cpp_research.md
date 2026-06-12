# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextDarwin_arm64.cpp

## Purpose
`RegisterContextDarwin_arm64.cpp` implements LLDB's Darwin ARM64 register context. It handles ARM64 register metadata, cached Mach thread states, register conversions, all-register serialization, and hardware watchpoints.

## Important APIs/data structures
It uses register info arrays from `RegisterInfos_arm64.h`, static register-set arrays, and `RegisterContextDarwin_arm64` methods for GPR/FPU/EXC/DBG handling. Structures are `GPR`, `FPU`, `EXC`, and `DBG`.

## Control flow
Register-set reads and writes follow the same cache pattern as the ARM version. `ReadRegister` maps x/w registers, vector registers, scalar float/double aliases, FPSR/FPCR, and exception registers into `RegisterValue`. `WriteRegister` updates cached structures then writes the set. Watchpoint setup validates size/access, computes a byte mask within a 4-byte aligned word, finds a free WCR slot, and writes DBG state.

## Dependencies
It depends on Darwin constants, ARM64 DWARF/EH-frame register enums, `InstructionUtils`, `DataExtractor`, endian utilities, logging, `sysctl` on Apple hosts, and LLDB register/value types.

## Integration points
Darwin ARM64 process plugins provide Mach `DoRead*`/`DoWrite*` hooks underneath this common register-context implementation.

## Risks
The x/w register aliasing and vector scalar aliases require byte-order-correct extraction. Host-only watchpoint count autodetection via `sysctlbyname` falls back to fixed remote assumptions outside Apple ARM64 builds.

## Test/build signals
Darwin ARM64 tests should cover x/w alias reads, vector/s/d register aliases, register-kind mappings, read/write-all buffers, and hardware watchpoint validation.
