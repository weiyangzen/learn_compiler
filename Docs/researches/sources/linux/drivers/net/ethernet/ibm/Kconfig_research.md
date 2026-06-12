# Research: sources/linux/drivers/net/ethernet/ibm/Kconfig

## Purpose

This Kconfig file defines the IBM Ethernet vendor menu and the top-level configuration entries for IBM network drivers in this directory. It gates IBM Ethernet choices by platform capability and wires in the EMAC subdirectory configuration plus eHEA, IBM virtual Ethernet, IBMVNIC, and IBMVETH KUnit options.

## Important APIs/Data Structures

- `config NET_VENDOR_IBM` is the vendor umbrella option. It defaults to `y` but depends on `PPC_PSERIES`, `PPC_DCR`, or `IBMEBUS && SPARSEMEM`.
- `config IBMVETH` enables the IBM LAN Virtual Ethernet driver on `PPC_PSERIES`.
- `config IBMVETH_KUNIT_TEST` enables KUnit tests for built-in IBMVETH when KUnit is available.
- `source "drivers/net/ethernet/ibm/emac/Kconfig"` imports the embedded PowerPC EMAC options.
- `config EHEA` enables the pSeries eHEA driver and depends on `IBMEBUS && SPARSEMEM`.
- `config IBMVNIC` enables the IBM Virtual NIC driver on `PPC_PSERIES`.

## Control Flow

Kconfig evaluation first checks whether the platform can expose IBM Ethernet hardware. If `NET_VENDOR_IBM` is disabled, all enclosed device prompts are hidden. If enabled, the menu exposes IBMVETH and IBMVNIC for pSeries, includes EMAC's own Kconfig for `PPC_DCR`, and exposes eHEA only on IBM eBus systems with sparse memory support.

## Dependencies

This file depends on architecture/platform symbols supplied elsewhere in the kernel configuration: `PPC_PSERIES`, `PPC_DCR`, `IBMEBUS`, `SPARSEMEM`, `KUNIT`, and `KUNIT_ALL_TESTS`. It also depends on the EMAC subdirectory Kconfig path being valid.

## Integration Points

The symbols declared here are consumed by `sources/linux/drivers/net/ethernet/ibm/Makefile` to decide which objects or subdirectories are built. `CONFIG_EHEA` selects the eHEA module build, `CONFIG_IBM_EMAC` comes from the included EMAC Kconfig, and the virtual driver symbols map to `ibmveth.o` and `ibmvnic.o`.

## Risks

The eHEA dependency on both `IBMEBUS` and `SPARSEMEM` reflects runtime assumptions in its memory-registration code; weakening it could expose unsupported builds. The `IBMVETH_KUNIT_TEST` dependency requires `KUNIT=y && IBMVETH=y`, so module configurations will not build this test. The vendor umbrella can hide all IBM drivers even when individual platform symbols are enabled.

## Test/Build Signals

Configuration signals include `CONFIG_NET_VENDOR_IBM=y` exposing the IBM menu and `CONFIG_EHEA=m/y`, `CONFIG_IBM_EMAC=m/y`, `CONFIG_IBMVETH=m/y`, or `CONFIG_IBMVNIC=m/y` enabling corresponding builds. Build signals are the Makefile selecting `ehea/`, `emac/`, `ibmveth.o`, or `ibmvnic.o` without unmet dependency warnings.
