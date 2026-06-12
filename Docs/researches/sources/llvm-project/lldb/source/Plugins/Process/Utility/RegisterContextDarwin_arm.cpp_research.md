# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextDarwin_arm.cpp

## Purpose
`RegisterContextDarwin_arm.cpp` implements LLDB's Darwin 32-bit ARM register context, including register metadata, cached register-set reads/writes, register-kind conversion, and hardware breakpoint/watchpoint support.

## Important APIs/data structures
The file defines ARM register-number enums, `g_register_infos`, GPR/FPU/EXC register sets, and methods on `RegisterContextDarwin_arm`. Important structures come from the header: `GPR`, `FPU`, `EXC`, and `DBG`.

## Control flow
Read methods lazily call `DoReadGPR/FPU/EXC/DBG` and cache status per set. Write methods require a cached set, call `DoWrite*`, then invalidate read state. `ReadRegister` and `WriteRegister` switch on LLDB register numbers to move values between `RegisterValue` and cached structures. Hardware breakpoint/watchpoint setup reads DBG state, finds a free slot, encodes address/select/control bits, writes DBG state, and returns the slot index.

## Dependencies
It depends on Darwin constants, `InstructionUtils`, ARM DWARF/EH-frame register enums, `RegisterValue`, `DataBufferHeap`, `DataExtractor`, endian utilities, logging, and `RegisterInfo` definitions.

## Integration points
Darwin ARM process plugins subclass or instantiate this context and implement the Mach thread-state `DoRead*`/`DoWrite*` hooks.

## Risks
Register indexing is dense and easy to corrupt; several memcpy pointer advances use `sizeof(gpr)` when moving past FPU data, which is a sensitive layout area. Hardware debug support has host-conditional autodetection and fallback counts for remote cases.

## Test/build signals
Darwin ARM register tests should cover all register sets, DWARF/EHFrame/generic mapping, read/write-all buffers, Thumb and ARM breakpoints, and 1-4 byte watchpoints.
