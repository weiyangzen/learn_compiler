# Research: sources/linux/arch/parisc/kernel/syscalls/Makefile

## Purpose
This Makefile controls how the local PARISC objects, generated headers, or embedded images are built and wired into Kbuild.

## Important APIs/Data Structures
- Important build directives: `kapi := arch/$(SRCARCH)/include/generated/asm`; `uapi := arch/$(SRCARCH)/include/generated/uapi/asm`; `syscall := $(src)/syscall.tbl`; `syshdr := $(srctree)/scripts/syscallhdr.sh`; `systbl := $(srctree)/scripts/syscalltbl.sh`; `quiet_cmd_syshdr = SYSHDR  $@`; `cmd_syshdr = $(CONFIG_SHELL) $(syshdr) --emit-nr --abis common,$* $< $@`; `quiet_cmd_systbl = SYSTBL  $@`.

## Control Flow
Control flow is build-time only: Kbuild expands the declared variables, evaluates pattern rules, and invokes the referenced tools or scripts when the target artifacts are requested.

## Dependencies
- Depends on the source files, scripts, and Kbuild variables named in the target and rule declarations.

## Integration Points
- Feeds generated or built artifacts into the surrounding PARISC build graph.

## Risks
- Wrong target or dependency declarations can leave stale generated headers or missing objects at link time.

## Test/Build Signals
- Build signal comes from successful generation or linkage of the declared targets and rules in this file.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
