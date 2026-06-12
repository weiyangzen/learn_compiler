# Research: sources/linux/tools/arch/arm64/tools/Makefile

## Purpose
- Generates arm64 tools system-register definition headers from the kernel arm64 sysreg table.

## Important APIs/Data Structures
- `top_srcdir` is inferred from the current directory when not provided.
- `arm64_tools_dir`, `arm64_sysreg_tbl`, `arm64_gen_sysreg`, `arm64_generated_dir`, and `arm64_sysreg_defs` locate inputs and output.
- `all` depends on the generated `asm/sysreg-defs.h` file.
- The generation rule creates the output directory and runs `awk -f gen-sysreg.awk sysreg > sysreg-defs.h`.

## Control Flow
- `make all` resolves the output header target.
- The target recipe runs `$(call rule_mkdir)` for the generated include directory, then invokes the AWK generator on the sysreg table.
- The included `tools/scripts/Makefile.include` supplies shared helper rules such as directory creation.

## Dependencies
- Depends on the kernel tree arm64 `tools/sysreg` table and `tools/gen-sysreg.awk` script under `$(top_srcdir)/arch/arm64/tools`.
- Depends on `tools/scripts/Makefile.include` and a working `awk`.
- Uses `$(OUTPUT)` to place generated headers under the tools build output tree.

## Integration Points
- Produces the `asm/sysreg-defs.h` included by `sources/linux/tools/arch/arm64/include/asm/sysreg.h`.
- Part of the tools build path that keeps arm64 generated system-register definitions synchronized with the architecture table.
- Can be invoked from tools builds that need generated arm64 include files before compiling consumers.

## Risks
- Incorrect `top_srcdir` inference can point the generator at the wrong tree depth.
- Stale generated output causes `sysreg.h` consumers to miss or misname system registers.
- The generator relies on AWK script/table compatibility; changes to table syntax require matching generator updates.

## Test/Build Signals
- Build signal is creation of `$(OUTPUT)arch/arm64/include/generated/asm/sysreg-defs.h`.
- A clean downstream compile of arm64 tools including `asm/sysreg.h` confirms the generated header is usable.
