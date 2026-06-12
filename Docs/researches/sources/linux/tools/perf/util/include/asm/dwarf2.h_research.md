# Research: sources/linux/tools/perf/util/include/asm/dwarf2.h

## Purpose
This compatibility header provides no-op DWARF CFI macros for perf builds that include kernel x86 assembly files such as `memcpy_64.S` or `memset_64.S`.

## Important APIs/Data Structures
The file defines `CFI_STARTPROC`, `CFI_ENDPROC`, `CFI_REMEMBER_STATE`, and `CFI_RESTORE_STATE` as empty macros under an include guard.

## Control Flow
There is no runtime control flow. The only behavior is preprocessing expansion of CFI annotations to nothing.

## Dependencies
The file has no includes. It depends on included assembly accepting empty CFI macro expansions in the user-space perf build.

## Integration Points
It bridges kernel assembly annotation conventions into the perf tools build, allowing shared assembly to assemble without the kernel's full DWARF annotation environment.

## Risks
Empty CFI macros mean generated objects may lack unwind metadata that kernel builds might otherwise emit. If perf starts relying on unwinding through these assembly routines, this stub could become insufficient.

## Test/Build Signals
The primary signal is successful assembly/compile of imported x86 memory routines. Object metadata inspection could confirm whether lack of CFI is acceptable, but there is no direct unit behavior.
