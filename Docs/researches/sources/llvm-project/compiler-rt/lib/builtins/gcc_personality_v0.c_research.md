# Research: sources/llvm-project/compiler-rt/lib/builtins/gcc_personality_v0.c

## Purpose
Implements the C cleanup/unwind personality symbol `__gcc_personality_v0` and related variants used when C code with cleanup attributes participates in exception unwinding.

## Important APIs/Data Structures
Key helpers are `readULEB128`, `readEncodedPointer`, and `continueUnwind`. Public entry points vary by exception model: `__gcc_personality_sj0` for SJLJ, `__gcc_personality_v0` for DWARF/ARM EHABI, an SEH helper wrapper, and `__gcc_personality_seh0` on Windows SEH. It defines DW_EH_PE pointer-encoding constants and optional pointer-authentication annotations.

## Control Flow
The personality reads LSDA metadata, decodes call-site table entries, compares the current instruction pointer against call-site ranges, and installs a landing pad/context when cleanup action is found. If no landing pad applies, it continues unwinding. Platform branches adapt signatures and accessors for SJLJ, ARM EHABI, DWARF, and SEH.

## Dependencies
Includes `int_lib.h`, `<unwind.h>`, `<stddef.h>`, optional ARM EHABI helper declarations, Windows SEH headers, and optional `ptrauth.h` support.

## Integration Points
Integrated with system unwinders and compiler-generated exception tables. It is linked by compiler-rt builtins for C object files that need cleanup personality support.

## Risks
Unwind metadata parsing is ABI-critical. Pointer encoding bases, PC-relative adjustment, ptrauth annotations, ARM EHABI signatures, and SEH forwarding must match platform unwinders exactly or exceptions can skip cleanups or crash.

## Test/Build Signals
Build signals include compiling under each exception model/target configuration. Tests should throw through C frames with cleanup attributes, exercise SJLJ/DWARF/EHABI/SEH variants where supported, and validate ptrauth builds on Apple targets.
