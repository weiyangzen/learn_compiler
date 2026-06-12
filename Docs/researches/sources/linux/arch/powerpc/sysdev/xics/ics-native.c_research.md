# Research: sources/linux/arch/powerpc/sysdev/xics/ics-native.c

## Purpose
Implements the native MMIO-backed XICS Interrupt Source Controller backend for systems that expose interrupt source XIVE entries directly in hardware.

## Important APIs/Data Structures
The main API is `ics_native_init()`, which discovers and registers one or more source-controller instances. Core data structures are `struct ics_native`, the embedded `struct ics`, and the `irq_chip` `ics_native_irq_chip`.

## Control Flow
`ics_native_init()` patches the chip EOI callback to the selected ICP backend and scans DT for `openpower,xics-sources` nodes. Each node is handed to `ics_native_add_one()`, which allocates controller state, maps MMIO, reads the `interrupt-ranges` property, and registers the resulting `ics` object with the common XICS layer. Runtime unmask writes a server/priority pair into the source's XIVE slot, startup additionally unmasks PCI MSI sources at the device level if needed, mask writes `0xff`, and affinity updates rewrite the server field after consulting `xics_get_irq_server()`.

## Dependencies
Depends on OF mapping/property parsing, MMIO accessors, optional PCI MSI helpers, and the common XICS interfaces in `asm/xics.h`.

## Integration Points
This backend provides the `ics` object consumed by `xics-common.c`, allowing the common IRQ domain to bind Linux IRQs to native source-controller operations.

## Risks
Only one interrupt range per controller is effectively supported even though the property may contain more. The implementation assumes DT ranges and MMIO layout are accurate; otherwise mask/unmask operations silently hit the wrong slots.

## Test/Build Signals
There are no self-tests. Runtime signals include `ICS native initialized for sources ...` messages and successful registration of at least one backend.
