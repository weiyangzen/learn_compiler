# Research: sources/linux/arch/arm64/boot/dts/freescale/imx94-clock.h

## Purpose

This header defines the numeric clock IDs for the i.MX94 clock tree as exposed to Linux devicetree consumers. Its job is to provide stable symbolic constants that DTS files can use in clock specifiers instead of raw integers. The file enumerates roots, PLL outputs, PFDs, domain clocks, peripheral clocks, selector nodes, and a few reserved slots.

## Important APIs/data structures

- The primary data structure is a flat integer ID namespace: `#define IMX94_CLK_* <number>`.
- IDs start from foundational sources such as `IMX94_CLK_EXT`, `IMX94_CLK_32K`, `IMX94_CLK_24M`, and `IMX94_CLK_FRO`, then expand through PLL VCOs, PFDs, domain buses, processor clusters, networking, storage, serial buses, audio, and selector endpoints.
- `IMX94_CLK_RESERVED18` through `IMX94_CLK_RESERVED23` show intentional holes in the numbering, preserving ABI stability or alignment with hardware/firmware-defined indices.
- Later entries like `IMX94_CLK_SEL_EXT`, `IMX94_CLK_SEL_A55C0`, and `IMX94_CLK_NPU_CGC` indicate that the namespace includes more than leaf peripheral gates; it also models selectors and internal clock-control nodes.
- The contiguous numbering up to `182` suggests these IDs are consumed as array indices or provider-specific clock handles inside the kernel clock driver.

## Control flow

There is no executable logic in the header. The effective flow is:

1. A DTS includes `imx94-clock.h`.
2. Device nodes reference `IMX94_CLK_*` values in `clocks = <&provider ID>;`, `assigned-clocks`, or related properties.
3. The DTB carries those numeric IDs to runtime.
4. The i.MX94 clock controller driver maps the ID to a specific clock node, gate, mux, divider, or PLL output.

The file’s ordering is meaningful because it mirrors the provider’s internal ID table. Any consumer assuming a different order would break compatibility.

## Dependencies

- Depends on the devicetree clock binding for the i.MX94 clock provider.
- Depends on the Linux i.MX94 clock driver using the exact same numeric namespace.
- Depends on DTS authors pairing these IDs with the correct clock controller phandle and correct clock-cell count.
- Closely tied to the SoC clock topology defined by NXP hardware documentation or firmware interfaces.

## Integration points

- Direct integration point is any i.MX94 DTS or DTSI file that declares clocks, clock-names, assigned clocks, or parent relationships.
- Peripheral nodes for CAN, I2C, SPI, UART, SAI, USDHC, ENET, ECAT, display, HSIO, NPU, CPU domains, and timers all potentially consume these IDs.
- Clock framework integration is indirect but central: the symbolic ID must resolve through the provider driver into a `struct clk` tree node.
- The presence of processor, bus, and selector IDs means this header also matters for performance/power configuration, not just peripheral enablement.

## Risks

- The main risk is ABI drift: if the kernel clock driver changes its internal ordering without updating this header and all DTS users, clock references will silently point to the wrong node.
- Reserved slots make it clear the numbering must remain stable; collapsing or reusing them would be hazardous.
- Similar names across SoC families can tempt copy-paste errors in DTS files, especially for common peripherals like `LPUART`, `LPSPI`, or `USDHC`.
- Because the header is only a flat ID list, there is no local indication of parentage, rates, or gating behavior; misuse is easy if a DTS author infers semantics from the name alone.
- Selector IDs and functional clocks live in the same namespace, so consumers must know from the binding whether a given property expects a selectable root, gate, or leaf clock.

## Test/build signals

- The file is structurally sound: include guards, SPDX tag, monotonic numbering, and a clean terminator.
- A strong build signal is successful DT compilation of i.MX94 boards that include this header.
- Runtime validation should confirm that devices probe with working clocks and that `assigned-clocks` / `assigned-clock-parents` operations succeed without clock framework errors.
- Since IDs likely index provider tables, boot-time warnings from the clock driver or failed lookups are important signals of mismatch.
- There are no tests in the header itself; the practical validation surface is DTS build success plus hardware bring-up across multiple clock consumers.
