# Research: sources/linux/arch/mips/mti-malta/malta-setup.c

## Purpose
Handles higher-level Malta platform setup after PROM init: DT selection and rewriting, PCI and DMA bring-up, fixed I/O resource reservation, coherency configuration, optional floppy activation, and console/screen quirks.

## Important APIs/data structures
- `standard_io_resources[]` reserves legacy ISA I/O ranges.
- `get_system_type()` returns `"MIPS Malta"`.
- Optional helpers include `fd_activate()`, `screen_info_setup()`, and `bonito_quirks_setup()`.
- `plat_setup_iocoherency()` enables or disables hardware DMA coherency based on Bonito or IOCU state.
- `pci_clock_check()` appends `pci_clock=` to the command line when jumper-selected PCI speed differs from 33 MHz.
- `plat_get_fdt()` returns `__dtb_start`, and `plat_mem_setup()` is the main board memory/setup entry point.

## Control flow
`plat_mem_setup()` fetches the built-in DT, passes it through `malta_dt_shim()`, then calls `__dt_setup_arch()`. It initializes PCI BIOS support, inserts standard I/O resources, enables DMA channel 4, applies Bonito quirks and coherency policy, patches the command line with PCI clock info, and optionally enables the floppy controller and VGA console state.

## Dependencies
Depends on firmware command-line access, Malta board headers, OF/FDT setup, DMA and PCI support, optional VGA console code, and the DT shim implemented in `malta-dtshim.c`.

## Integration points
This is the central post-PROM board setup hook for Malta. It links DT preparation, DMA coherency policy, PCI setup, and legacy device enablement into a single board entry path.

## Risks
The file mutates global boot state such as the command line and DMA coherency mode. Incorrect decisions here can create subtle I/O coherency bugs or boot-device regressions.

## Test/build signals
Observable signals include printed coherency mode, PCI clock warnings, and EVA activation messages. Functional validation requires Malta boot with PCI, DMA, and optional legacy devices.
