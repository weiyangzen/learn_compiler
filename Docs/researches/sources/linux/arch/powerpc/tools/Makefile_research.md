# Research: sources/linux/arch/powerpc/tools/Makefile

## Purpose
This Makefile fragment adds the PowerPC-specific generated assembly file used by out-of-line ftrace stubs and wires the shell generator into Kbuild’s `if_changed` mechanism.

## Important APIs/data structures
- `quiet_cmd_gen_ftrace_ool_stubs` / `cmd_gen_ftrace_ool_stubs`: Kbuild command template for generating `vmlinux.arch.S`.
- Target rule:
  - `$(obj)/vmlinux.arch.S: $(src)/ftrace-gen-ool-stubs.sh vmlinux.o FORCE`
- Variables passed to the script:
  - `CONFIG_PPC_FTRACE_OUT_OF_LINE_NUM_RESERVE`
  - `CONFIG_64BIT`
  - `OBJDUMP`
  - `vmlinux.o`
- `targets += vmlinux.arch.S`

## Control flow
- During the architecture build, Kbuild invokes `ftrace-gen-ool-stubs.sh` whenever `vmlinux.o` or the script changes.
- The script emits an assembly file that reserves trampoline-stub storage in dedicated sections for built-in text and init text.

## Dependencies
- Relies on Kbuild macros such as `if_changed`.
- Depends directly on `ftrace-gen-ool-stubs.sh`, the built object `vmlinux.o`, and objdump availability.

## Integration points
- Feeds generated assembly into the arch link stage so ftrace has statically reserved out-of-line stub space.
- Works together with `ftrace_check.sh` and compiler capability checks elsewhere in `arch/powerpc/tools`.

## Risks
- If the generation rule or config parameter mismatches the actual relocation count, reserved stub capacity can be insufficient.
- The rule assumes `vmlinux.o` already contains `__patchable_function_entries` relocations for analysis.

## Test/build signals
- Build signal is successful generation of `vmlinux.arch.S`.
- Failures surface as Kbuild rule errors or later link-time/ftrace-range issues.
