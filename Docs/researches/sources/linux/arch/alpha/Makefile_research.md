# Research: sources/linux/arch/alpha/Makefile

## Purpose
Alpha architecture Makefile that injects Alpha-specific compiler, linker, CPU tuning, library, and boot image settings into the global kernel build.

## Important APIs/Data Structures
- targets/rules: $(boot)/vmlinux.gz, archheaders
- key variables: NM, LDFLAGS_vmlinux, CHECKFLAGS, cflags-y, cpuflags-$(CONFIG_ALPHA_EV56), cpuflags-$(CONFIG_ALPHA_POLARIS), cpuflags-$(CONFIG_ALPHA_SX164), cpuflags-$(CONFIG_ALPHA_EV6), cpuflags-$(CONFIG_ALPHA_EV67), cpuflags-$(CONFIG_ALPHA_GENERIC), KBUILD_CFLAGS, libs-y, LIBS_Y, boot

## Control Flow
GNU make evaluates variable assignments first, then activates the relevant targets depending on the requested goal. The interesting flow here is the dependency graph between generated artifacts, phony preparation targets, and recursive descents into subdirectories.

## Dependencies
- The file has minimal direct dependencies beyond the default compiler/toolchain for its language.

## Integration Points
- Exports Alpha-specific flags and boot targets that are consumed by the global kernel `Makefile` and the Alpha boot sub-Makefile.
- The rules participate in a larger recursive make graph; the target names listed here are entry points or intermediates, not self-contained standalone scripts.

## Risks
- Heavily architecture-specific behavior means small ABI, calling-convention, or unwind-metadata changes can invalidate assumptions without obvious compile failures.
- These files change policy or build graph behavior globally, so a local-looking edit can ripple into many unrelated targets.

## Test/Build Signals
- The practical signal is whether the declared targets generate expected artifacts and whether recursive make goals succeed without stale or missing intermediates.
