# Research: sources/linux/arch/riscv/kernel/vendor_extensions/Makefile

## Purpose
Defines which vendor-extension source files are built for the RISC-V kernel based on Kconfig options.

## Important APIs/Data Structures
- `obj-$(CONFIG_RISCV_ISA_VENDOR_EXT_*)` assignments are the only interface here.
- Object targets: `andes.o`, `mips.o`, `mips_hwprobe.o`, `sifive.o`, `sifive_hwprobe.o`, `thead.o`, `thead_hwprobe.o`.

## Control Flow
- Kbuild expands each `obj-*` assignment during configuration.
- Enabling a vendor config pulls in its descriptor file and, where applicable, its hwprobe file.
- MIPS, SiFive, and T-Head each split registration and hwprobe reporting into separate objects.

## Dependencies
- Depends on corresponding Kconfig symbols being defined elsewhere in the architecture tree.
- Depends on each listed `.c` file exporting the symbols referenced by common vendor-extension code.

## Integration Points
- Supplies the concrete objects consumed by `vendor_extensions.c`.
- Controls whether hwprobe handlers for vendor-specific keys are available at link time.

## Risks
- Missing an object line for a new vendor file would compile out functionality even if headers and common tables were added.
- The split between registration and hwprobe objects means config mismatches can create unresolved symbol risks.

## Test/Build Signals
- Build output is the primary signal: enabled configs must produce the expected `.o` files.
- Link-time failures will surface if common code references symbols whose object was not selected.
