# Research: sources/linux/arch/mips/sni/setup.c

## Purpose
Handles platform setup for `sources/linux/arch/mips/sni/setup.c`, including machine identification, memory or device registration, and wiring generic MIPS hooks into board-specific behavior.

## Important APIs/Data Structures
- function `sni_display_setup()` calling `ArcGetDisplayStatus, vgacon_register_screen`
- function `sni_console_setup()` calling `prom_getenv, strncmp, strscpy`
- function `sni_idprom_dump()` calling `pr_debug, printk`
- function `plat_mem_setup()` calling `set_io_port_base, Setup, read_c0_prid`
- function `quirk_cirrus_ram_size()` calling `pci_read_config_word, vga_wseq`

## Control Flow
- Top-level execution visible in this file follows the function order: `sni_display_setup()` -> `ArcGetDisplayStatus, vgacon_register_screen`; `sni_console_setup()` -> `prom_getenv, strncmp, strscpy, add_preferred_console`; `sni_idprom_dump()` -> `pr_debug, printk`; `plat_mem_setup()` -> `set_io_port_base, Setup, read_c0_prid, pr_debug`; `quirk_cirrus_ram_size()` -> `pci_read_config_word, vga_wseq`.

## Dependencies
- Included headers: `linux/eisa.h`, `linux/init.h`, `linux/export.h`, `linux/console.h`, `linux/screen_info.h`, `linux/string.h`, `asm/fw/arc/types.h`, `asm/sgialib.h`, `asm/mipsprom.h`, `asm/bootinfo.h`.
- Externally supplied symbols referenced directly here include `void sni_machine_restart(char *command)`, `void sni_machine_power_off(void)`.

## Integration Points
- Exports symbol `sni_brd_type` to other objects or modules.

## Risks
- Failure handling is coarse-grained in places, often escalating directly to restart, panic, or permanent halt rather than staged recovery.
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.

## Test/Build Signals
- There are no local tests in the file; the main signals are successful compilation, link, and target-platform bring-up.
