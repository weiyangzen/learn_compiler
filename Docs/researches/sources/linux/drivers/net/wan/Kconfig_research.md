# Research: sources/linux/drivers/net/wan/Kconfig

## Purpose

`drivers/net/wan/Kconfig` defines the kernel configuration menu for WAN network interface support. It gates the generic HDLC layer, protocol helpers, several HDLC-capable hardware drivers, firmware build support for wanXL, Freescale/Slic/IXP4xx WAN drivers, and LAPB-over-Ethernet support.

## Important APIs/Data Structures

This is Kconfig metadata rather than C code. The top-level `menuconfig WAN` enables the WAN menu. Important symbols include `HDLC`, `HDLC_RAW`, `HDLC_RAW_ETH`, `HDLC_CISCO`, `HDLC_FR`, `HDLC_PPP`, `HDLC_X25`, `PCI200SYN`, `WANXL`, `WANXL_BUILD_FIRMWARE`, `PC300TOO`, `N2`, `C101`, `FARSYNC`, `FSL_QMC_HDLC`, `FSL_UCC_HDLC`, `SLIC_DS26522`, `IXP4XX_HSS`, and `LAPBETHER`.

Most symbols are `tristate`, allowing built-in, module, or disabled builds. `WANXL_BUILD_FIRMWARE` is a `bool` for rebuilding firmware. The file also sources `drivers/net/wan/framer/Kconfig`.

## Control Flow

Configuration flow starts with `menuconfig WAN`; all symbols in the file are inside `if WAN`. The generic HDLC symbol can be selected independently, and the protocol modules depend on it. Hardware drivers add their own bus/platform constraints: PCI drivers depend on `PCI`, ISA drivers such as `N2` and `C101` depend on `ISA`, and SoC drivers depend on controller/platform symbols. `HDLC_X25` has a compound dependency requiring compatible LAPB/HDLC module or built-in configuration. The file emits a comment when X.25/LAPB support is disabled by an incompatible dependency combination.

## Dependencies

The primary dependency is the top-level `WAN` menu. Several options depend on `HDLC`, while others depend on `PCI`, `ISA`, `HAS_IOPORT`, `CPM_QMC`, `QUICC_ENGINE`, `SPI`, platform architecture symbols, `COMPILE_TEST`, `IXP4XX_NPE`, `IXP4XX_QMGR`, `OF`, `LAPB`, and `X25`. `SLIC_DS26522` selects `BITREVERSE`; `IXP4XX_HSS` selects `MFD_SYSCON`.

## Integration Points

The symbols declared here drive object selection in the companion `drivers/net/wan/Makefile`. For this work item, `CONFIG_C101` maps to `c101.o`, and the `C101` help text identifies the Moxa C101 ISA HDLC card driver implemented by `c101.c`. `WANXL_BUILD_FIRMWARE` integrates with Makefile firmware-generation rules. The `framer/Kconfig` source line integrates additional WAN framer configuration into the same menu.

## Risks

Kconfig dependency mistakes can expose drivers on unsupported buses or hide valid build combinations. The X.25 dependency expression is easy to misread because module and built-in combinations are handled explicitly. Firmware rebuilding for wanXL depends on external m68k toolchain/hexdump availability and is intentionally hidden behind a separate boolean. ISA-only drivers such as C101 require legacy hardware support and should not be enabled without `ISA`.

## Test/Build Signals

Build signals are generated configuration results: selecting `WAN=y` or `m` exposes the submenu; selecting `HDLC` enables HDLC protocol options and dependent drivers; selecting `C101=m` with `HDLC` and `ISA` should cause `c101.o` to be built as a module through the Makefile. Kconfig validation should test representative built-in/module combinations for `HDLC_X25`, PCI-only drivers, ISA-only drivers, and firmware build disabled/enabled cases.
