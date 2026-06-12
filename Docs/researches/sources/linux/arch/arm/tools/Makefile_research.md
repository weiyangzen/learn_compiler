# Research: sources/linux/arch/arm/tools/Makefile

## Purpose
This kbuild fragment generates ARM syscall and machine-type helper headers/assembly from source tables and scripts. It is part of the architecture build pipeline rather than runtime code.

## Important APIs/data structures
- Directory variables `gen`, `kapi`, `uapi`, and script paths `syshdr`, `sysnr`, `systbl`, `syscall`.
- Generated targets:
  - `arch/$(ARCH)/include/generated/calls-oabi.S`
  - `arch/$(ARCH)/include/generated/calls-eabi.S`
  - `arch/$(ARCH)/include/generated/asm/unistd-nr.h`
  - `arch/$(ARCH)/include/generated/asm/mach-types.h`
  - `arch/$(ARCH)/include/generated/uapi/asm/unistd-oabi.h`
  - `arch/$(ARCH)/include/generated/uapi/asm/unistd-eabi.h`
- Custom commands `cmd_gen_mach`, `cmd_syshdr`, `cmd_systbl`, `cmd_sysnr`.

## Control flow
- The `kapi` phony target builds kernel-internal generated headers and syscall assembly.
- The `uapi` phony target builds exported syscall headers.
- `$(shell mkdir -p ...)` ensures output directories exist before rule execution.
- Pattern rules invoke:
  - `gen-mach-types` to derive `mach-types.h`
  - `scripts/syscallhdr.sh` for ABI-specific `unistd-*.h`
  - local `syscallnr.sh` for `unistd-nr.h`
  - `scripts/syscalltbl.sh` for syscall dispatch assembly

## Dependencies
- Local inputs: `syscall.tbl`, `syscallnr.sh`, `gen-mach-types`, `mach-types`.
- Shared scripts: `scripts/syscallhdr.sh`, `scripts/syscalltbl.sh`.
- Kbuild `if_changed` infrastructure and `CONFIG_SHELL`.

## Integration points
- Produces generated headers consumed by ARM kernel and UAPI builds.
- Produces syscall assembly used by ARM syscall entry code elsewhere in the architecture tree.
- Bridges source tables and scripts into reproducible generated artifacts.

## Risks
- Generation is sensitive to script correctness and table format stability.
- The unconditional `mkdir -p` shell side effect is simple but unusual; if path variables changed unexpectedly it could write into the wrong location during build.

## Test/build signals
- Successful generation of the expected headers and `calls-*.S` files is the main signal.
- Build failures usually come from malformed syscall tables, missing scripts, or stale generated dependencies.
