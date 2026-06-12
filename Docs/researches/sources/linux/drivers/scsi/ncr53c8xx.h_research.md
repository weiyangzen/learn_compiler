# Research: sources/linux/drivers/scsi/ncr53c8xx.h

## Purpose

`ncr53c8xx.h` is the shared hardware and driver contract for the NCR/Symbios 53C8xx SCSI core implementation. It defines compile-time setup defaults, chip feature flags, MMIO register layout, endian-safe register access helpers, NCR SCRIPTS instruction encodings, scatter/gather descriptor formats, bus-provided device descriptors, per-command private state, and the exported entry points implemented by `ncr53c8xx.c`.

The header is not a simple declaration file. It encodes the controller ABI used by both host C code and the SCRIPTS engine. Offsets in `struct ncr_reg`, `struct scr_tblmove`, and `struct scr_tblsel` are consumed by macros that generate SCRIPTS instructions and by C code that writes MMIO registers.

## Important APIs/Data Structures

- Driver setup constants derive defaults from kernel configuration: tag limits, default sync period, disconnection, forced sync negotiation, parity checking, special features, bridge workaround policy, scatter/gather sizing, queue sizing, timer interval, target/LUN limits, and command-line support.
- `struct ncr_chip` describes a supported chip revision: revision id, max burst code, max synchronous offset, number of clock divisors, and feature bitmap.
- Feature flags such as `FE_WIDE`, `FE_ULTRA`, `FE_DBLR`, `FE_QUAD`, `FE_PFEN`, `FE_RAM`, `FE_DIFF`, `FE_DAC`, `FE_ISTAT1`, `FE_EHP`, `FE_MUX`, and `FE_EA` gate runtime setup in the C file.
- `struct ncr_driver_setup` is the tunable setup image. `SCSI_NCR_DRIVER_SETUP` and `SCSI_NCR_DRIVER_SAFE_SETUP` provide normal and fail-safe initializers.
- `struct ncr_reg` maps the controller's MMIO register file from offset `0x00` through C1010-era extended registers. It embeds register bit definitions for SCSI control/status, DMA status, interrupt status, timing, FIFO, scratch, STEST, CTEST, and phase-mismatch-related registers.
- `typedef u32 ncrcmd` is the SCRIPTS instruction word type.
- `struct scr_tblmove` is the two-word SCRIPTS table-indirect move descriptor: transfer size and bus address.
- `struct scr_tblsel` is the SCRIPTS selection descriptor; its byte layout changes under `SCSI_NCR_BIG_ENDIAN` so SCRIPTS loads the expected values.
- `struct ncr_slot` describes mapped bus resources supplied by probe code: base addresses, remapped virtual addresses, IRQ, and register pointer.
- `struct ncr_device` packages the Linux `struct device`, slot resources, chip descriptor, host SCSI ID, and differential mode hint for `ncr_attach()`.
- `struct ncr_cmd_priv` tracks whether command data has been DMA-mapped and which mapping form was used.
- Exported functions declared here are `ncr_attach()`, `ncr53c8xx_release()`, `ncr53c8xx_intr()`, `ncr53c8xx_init()`, and `ncr53c8xx_exit()`.

## Control Flow

The header shapes C-file control flow through macros and data layouts. At build time, configuration symbols choose default setup values and optional debug/integrity support. At attach time, bus-specific code constructs an `ncr_device` with an `ncr_chip` descriptor and passes it to `ncr_attach()`. The C file then reads `ncr_chip.features`, `ncr_slot` addresses, and setup defaults to initialize `struct ncb`, chip registers, SCRIPTS memory, and SCSI host limits.

During normal command execution, C code uses `struct ncr_reg` offsets through `REG()`, `INB()`, `OUTB()`, `INL()`, and related macros to access MMIO registers. SCRIPTS generation uses `SCR_*` opcodes, `REG()` offsets, and `struct scr_tblmove`/`struct scr_tblsel` layouts to create command streams and DMA-visible tables. Scatter/gather entries are filled with `ncr_build_sge()`, which writes size and address in the controller's expected SCRIPTS byte order.

During interrupt and error recovery, the same register bit definitions decode `DSTAT`, `SIST`, `ISTAT`, FIFO, bus phase, and SCSI mode state. Reset/attach logic also uses feature and setup macros to select clocking, parity, burst, prefetch, differential, LED, and bridge-workaround behavior.

## Dependencies

- The header includes `<scsi/scsi_host.h>` and depends on Linux kernel integer types, IO accessors, endian helpers, memory barriers, and architecture-specific raw read/write behavior through included context in the C file.
- Endian and architecture conditionals select register offset swizzling, raw IO access functions, and SCRIPTS byte order conversion through `cpu_to_scr()` and `scr_to_cpu()`.
- Kernel configuration symbols such as `CONFIG_SCSI_NCR53C8XX_MAX_TAGS`, `CONFIG_SCSI_NCR53C8XX_DEFAULT_TAGS`, `CONFIG_SCSI_NCR53C8XX_SYNC`, `CONFIG_SCSI_NCR53C8XX_TAGGED_QUEUE`, and parity/disconnect options directly affect compiled driver behavior.
- The SCRIPTS opcode constants depend on the NCR/Symbios hardware instruction set; they are consumed by the C file's static script tables and relocation binder.
- Public declarations depend on opaque Linux SCSI types such as `struct Scsi_Host`, `struct scsi_host_template`, and interrupt return types.

## Integration Points

- `ncr_attach()` is the main integration boundary for bus drivers. The bus layer provides register mappings, IRQ, revision/features, host ID, and differential mode through `struct ncr_device`.
- `ncr53c8xx_intr()` is the interrupt entry point that bus drivers can register against the IRQ in `ncr_slot`.
- `ncr53c8xx_init()` and `ncr53c8xx_exit()` manage the SPI transport template lifetime for modules or built-in initialization.
- The `INB/OUTB/INW/OUTW/INL/OUTL` macro family integrates `struct ncr_reg` with the `np->reg` pointer used throughout the implementation.
- `SCR_*` macros integrate C-side command construction with the on-chip SCRIPTS processor. The C file also relies on `SCR_NO_FLUSH`, `SCR_COPY`, and load/store variants to patch behavior based on feature flags such as `FE_PFEN`.
- `ncr_build_sge()` is the direct interface between Linux scatter/gather DMA mapping and the SCRIPTS table format.

## Risks

- Register layout correctness is critical. `offsetof(struct ncr_reg, field)` is used to generate both MMIO accesses and SCRIPTS register references, so padding, type changes, or wrong endian assumptions can address the wrong hardware register.
- `struct scr_tblsel` has endian-specific byte ordering. Any change to this layout can break target selection parameters without a compiler warning.
- Setup defaults are preprocessor-heavy. Different kernel configs can materially change queue depth, tags, sync negotiation, parity checking, and bus-reset behavior.
- The header contains support flags for many historical chip capabilities even though the C file comments say the current driver supports only the 53C720 core via external probe logic. Feature combinations supplied by bus code must match actual hardware.
- Bridge workaround macros such as `SCSI_NCR_PCIQ_MAY_REORDER_WRITES` and `SCSI_NCR_PCIQ_MAY_MISS_COMPLETIONS` imply sensitivity to posted writes, ordering, and interrupt behavior.
- SCRIPTS instruction constants are raw numeric encodings. Typos compile cleanly but can produce invalid controller programs.
- Queue sizing macros combine tag, target, and scatter constants; changing them can affect memory footprint, SCSI host limits, and SCRIPTS table sizes.

## Test/Build Signals

- Header build signals include successful compilation of `ncr53c8xx.c` with all referenced register fields, opcode macros, feature bits, setup initializers, and exported prototypes resolved.
- Architecture build coverage is important because endian/register-access branches alter `ncr_offb()`, `ncr_offw()`, raw IO helpers, `cpu_to_scr()`, `scr_to_cpu()`, and `struct scr_tblsel`.
- Runtime validation is indirect: attach logs, cache/snoop tests, successful SCRIPTS relocation, correct revision reporting, stable interrupts, successful negotiation, and clean command completion all depend on this header's constants and layouts.
- Failures that point back to this header include bad register reads/writes, invalid SCRIPTS opcodes, selection/reselection failures, wrong synchronous/wide settings, scatter/gather corruption, and compile-time initializer mismatches after SCSI API changes.
