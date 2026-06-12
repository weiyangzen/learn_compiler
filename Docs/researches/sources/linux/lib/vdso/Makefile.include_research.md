# Research: sources/linux/lib/vdso/Makefile.include

## Purpose
This include file gives architecture vDSO makefiles common paths for generic C sources and a command to reject dynamic relocations in linked vDSO images.

## Important APIs/Data Structures
It defines `GENERIC_VDSO_MK_PATH`, `GENERIC_VDSO_DIR`, `c-gettimeofday-$(CONFIG_GENERIC_GETTIMEOFDAY)`, `c-getrandom-$(CONFIG_VDSO_GETRANDOM)`, and the Kbuild command pair `quiet_cmd_vdso_check` / `cmd_vdso_check`.

## Control Flow
At build time, the file resolves its own directory, conditionally expands generic source paths for gettimeofday and getrandom, and defines a `readelf`-based validation command. The check scans relocation records, ignores `R_*_NONE`, and fails the build after deleting the output if dynamic relocations remain.

## Dependencies
It depends on Kbuild include semantics, `$(READELF)`, shell utilities, and config symbols from `Kconfig`.

## Integration Points
Architecture-specific vDSO build files include this fragment to reuse generic sources and validation. The relocation check is intended to run after linking a vDSO shared object.

## Risks
vDSO images cannot rely on runtime dynamic relocation, so missing this check can allow unusable images. The grep pattern intentionally tolerates linker-emitted none relocations but rejects real dynamic relocation types.

## Test/Build Signals
Successful vDSO builds run `VDSOCHK` without finding unsupported relocations. Failure prints "`dynamic relocations are not supported`" and removes the bad output.
