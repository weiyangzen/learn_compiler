# Research: sources/linux/arch/powerpc/tools/relocs_check.sh

## Purpose
This wrapper filters the generic kernel relocation checker to the subset of relocation types considered acceptable for PowerPC kernels, then warns about any remaining suspicious relocations.

## Important APIs/data structures
- Required arguments:
  - `objdump`
  - `nm`
  - `vmlinux`
- Delegated script:
  - `${srctree}/scripts/relocs_check.sh`
- Allowed relocation whitelist includes:
  - `R_PPC64_RELATIVE`
  - `R_PPC64_NONE`
  - `R_PPC64_UADDR64`
  - `R_PPC_ADDR16_LO`
  - `R_PPC_ADDR16_HI`
  - `R_PPC_ADDR16_HA`
  - `R_PPC_RELATIVE`
  - `R_PPC_NONE`

## Control flow
- Validates minimum argument count.
- Captures output from the generic relocation checker.
- Pipes it through `grep -F -w -v` against the embedded whitelist.
- Exits cleanly if nothing suspicious remains.
- Otherwise counts lines and prints a warning plus the offending relocations.

## Dependencies
- Environment variable `srctree`
- Generic `scripts/relocs_check.sh`
- `grep`, `wc`

## Integration points
- Build-time audit layered on top of the kernel-wide relocation checker.
- Encodes PowerPC-specific relocation policy in one place.

## Risks
- It warns rather than failing; problematic relocations can slip through automated builds if warnings are ignored.
- Whitelist maintenance is manual and must track linker/toolchain evolution.

## Test/build signals
- Pass signal: exit `0` with no output.
- Warning signal: prints `WARNING: <n> bad relocations` plus the filtered relocation lines.
