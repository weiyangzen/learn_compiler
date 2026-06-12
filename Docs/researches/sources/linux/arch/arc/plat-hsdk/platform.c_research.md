# Research: sources/linux/arch/arc/plat-hsdk/platform.c

## Purpose
This file performs HSDK-specific early hardware setup before normal driver probing. It configures GPIO interrupt pass-through behavior, AXI bridge aperture mappings, optional DMA coherency exposure in the device tree, SDIO clocking, and machine description binding for `snps,hsdk`.

## Important APIs/data structures
- `arc_hsdk_axi_dmac_coherent` is a writable data flag that controls whether DMAC ports are exposed as DMA-coherent.
- `hsdk_enable_gpio_intc_wire()` configures selected GPIO interrupt lines as a direct pass-through workaround for stacked interrupt-controller issues.
- `hsdk_tweak_node_coherency()` adds or removes the `dma-coherent` property from a named DT node in place.
- `enum hsdk_axi_masters` names each AXI master whose aperture registers are programmed.
- `hsdk_init_memory_bridge()` programs the full bridge layout and clears the PAE register because of documented RTL issues.
- `hsdk_init_memory_bridge_axi_dmac()` special-cases the two DMAC masters according to the coherency policy.
- `hsdk_init_early()` is the machine early-init entry point.

## Control flow
- Early init begins by programming the memory bridge for CPU, tunnel, HDMI, USB, Ethernet, SDIO, GPU, DMAC, and DVFS masters.
- Before enabling coherent DMAC routing, the code patches the boot DT's `/soc/dmac@80000` node so software-visible coherency metadata matches the hardware routing.
- It then writes the SDIO external clock divider to div-by-2 and enables the GPIO interrupt lines used by Bluetooth, HAPS, and the audio codec.
- `MACHINE_START` binds this flow to the `snps,hsdk` compatible string.

## Dependencies
- Uses libfdt and `initial_boot_params` for boot-time DT mutation.
- Uses raw MMIO helpers and ARC machine-description infrastructure.
- Depends on HSDK clock/reset and interrupt-controller expectations selected from Kconfig.

## Integration points
- The DT coherency tweak affects later DMA-mapping behavior for the DMAC device.
- AXI bridge programming establishes the visibility and routing of several peripherals before their drivers run.
- GPIO interrupt pass-through is a workaround specifically meant to make the generic DW APB interrupt controller usable in this topology.

## Risks
- The file contains many hardcoded register values derived from the hardware manual; incorrect values can break DMA, SDRAM visibility, or peripheral access.
- The code deliberately patches DT and hardware together; if either step fails independently, the file tries to avoid an inconsistent coherent/non-coherent state.
- PAE is force-cleared because of an RTL bug, so future hardware revisions could require revisiting these assumptions.

## Test/build signals
- Build is driven by the HSDK platform selection and unconditional `platform.o` inclusion.
- Runtime evidence includes successful boot on `snps,hsdk`, correct DMA behavior, working SDIO clocking, and expected interrupt delivery from pass-through-wired devices.
- DT patch failure emits `pr_err()` and suppresses DMAC bridge reconfiguration, making logs an important validation signal.
