# Research: sources/linux/arch/s390/tools/Makefile

## Purpose
Defines the host-side s390 build tools and the generated kernel headers they produce for facilities,
disassembly metadata, and relocation processing.

## Important APIs/Data Structures
Important variables are `kapi`, `kapi-hdrs-y`, `hostprogs`, `filechk_facility-defs.h`, and
`filechk_dis-defs.h`. The declared host tools are `gen_facilities`, `gen_opcode_table`, and
`relocs`.

## Control Flow
The build flow generates `include/generated/asm/facility-defs.h` from `gen_facilities`, generates
`include/generated/asm/dis-defs.h` by feeding `opcodes.txt` into `gen_opcode_table`, and builds
`relocs` as an auxiliary host program. The `kapi` phony target groups the header-generation side.

## Dependencies
Depends on the kernel host-tool build framework, `arch/$(ARCH)/tools/opcodes.txt`, and the source
files for each host program. `HOSTCFLAGS_gen_facilities.o += $(LINUXINCLUDE)` shows that at least
one generator consumes kernel headers.

## Integration Points
Integration is at build time rather than runtime: other s390 sources include the generated headers,
and the boot or module build may invoke `relocs` to process ELF relocation metadata. This file is
the index that makes those tools part of the normal architecture build.

## Risks
The main risk is stale generated headers if the dependency chain is broken. Because these host tools
encode architecture metadata, a mismatch between source tables and generated headers can cause quiet
disassembler or facility-definition drift.

## Test/Build Signals
Everything in this file is a build signal: phony targets, host program declarations, and generated
header rules. There are no runtime tests in the Makefile itself.
