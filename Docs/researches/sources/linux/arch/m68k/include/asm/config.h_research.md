# Research: sources/linux/arch/m68k/include/asm/config.h

## Purpose
This header declares the platform-specific bootinfo parsers and machine configuration entry points for the different m68k machine families.

## Important APIs/Data Structures
It exports `*_parse_bootinfo(const struct bi_record *record)` for Amiga, Apollo, Atari, BVME6000, HP300, Mac, MVME147, MVME16x, Q40, and Virt, plus `config_*()` functions for the corresponding machine setups and Sun3/Sun3x.

## Control Flow
The control flow is orchestrated elsewhere: early machine-detection code selects one or more parser/configuration routines from this declaration set and invokes them during boot.

## Dependencies
The file depends on `struct bi_record` being visible to includers, typically through `bootinfo.h` or related headers.

## Integration Points
It forms the declaration boundary between generic m68k early boot code and per-machine setup implementations.

## Risks
The interface is simple but central. Signature mismatches or omitted machine handlers will fail late in bring-up, and the declarations alone do not document ordering constraints between parse and config phases.

## Test/Build Signals
Signals are successful linkage of all referenced machine handlers and correct early boot on each supported platform family.
