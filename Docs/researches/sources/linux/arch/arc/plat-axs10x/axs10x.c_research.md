# Research: sources/linux/arch/arc/plat-axs10x/axs10x.c

## Purpose
This file provides early platform initialization and machine descriptions for Synopsys AXS101 and AXS103 boards. It programs board-specific control registers, IRQ routing, memory apertures, UART muxing, selected resets, and in the AXS103 case patches device-tree clock properties for unstable quad-core configurations.

## Important APIs/data structures
- `axs10x_enable_gpio_intc_wire()` converts a stacked GPIO interrupt block into a pass-through path so the main-board interrupt controller can feed the CPU interrupt controller directly.
- `axs10x_print_board_ver()` decodes packed FPGA build-date fields from board registers.
- `axs10x_early_init()` detects motherboard revision and runs common wiring/version logic.
- `struct aperture` plus `axc001_memmap`, `axc001_axi_tunnel_memmap`, and `axs_mb_memmap` describe 16-aperture AXI address-decoder layouts for AXS101.
- `axs101_set_memmap()` writes packed aperture selections and offsets into control registers.
- `axs101_early_init()` and `axs103_early_init()` are the board-specific entry points wired into `MACHINE_START`.

## Control flow
- AXS101 boot flow programs CPU-card, tunnel, and main-board memory maps, updates hardware decoder state, sets UART and interrupt muxes, resets selected peripherals, then falls into common board initialization.
- AXS103 boot flow optionally inspects the MCIP core-count register. If more than two cores are present, it locates `/cpu_card/core_clk` in the boot FDT and patches `assigned-clock-rates` down to 50 MHz.
- After optional DT patching, AXS103 configures UART muxing, tunnel I/O control, main-board interrupt routing, prints CPU-card FPGA version, and finishes with shared initialization.
- Two `MACHINE_START` blocks bind early-init callbacks to DT compatible strings `snps,axs101` and `snps,axs103`.

## Dependencies
- Uses memory-mapped I/O helpers, ARC machine-description macros, MCIP register access, and libfdt helpers.
- Depends on compile-time configuration (`CONFIG_AXS101`, `CONFIG_AXS103`, `CONFIG_ARC_MCIP`) to include the right board path.
- Consumes the boot FDT through `initial_boot_params`.

## Integration points
- Integrates with ARC machine selection through `.dt_compat` matching.
- Programs low-level hardware state expected by interrupt-controller, UART, Ethernet, USB, and memory clients before normal driver probing.
- The AXS103 DT patching directly mutates device-tree data that later clock consumers rely on.

## Risks
- This code hardcodes physical register addresses and reset/mux values, so board revision drift can break early boot badly.
- In-place FDT modification assumes the referenced node and property exist and are writable.
- Address-decoder programming is especially sensitive: a wrong aperture map can break memory or peripheral reachability before diagnostics are available.

## Test/build signals
- Build is gated by the platform Kconfig and selected board variant.
- Runtime signals are `pr_info()` version prints and successful DT-compatible machine matching.
- Failures would likely appear as very early boot hangs, missing interrupts, wrong UART routing, or inaccessible peripherals rather than graceful kernel errors.
