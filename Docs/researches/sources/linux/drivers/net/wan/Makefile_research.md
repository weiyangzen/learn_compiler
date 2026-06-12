# Research: sources/linux/drivers/net/wan/Makefile

## Purpose

`drivers/net/wan/Makefile` maps WAN-related Kconfig symbols to kernel objects and defines the optional firmware build pipeline for the SBE wanXL driver. It is the build-system counterpart to the WAN Kconfig file.

## Important APIs/Data Structures

The file uses standard Linux kbuild variables: `obj-$(CONFIG_...)` for conditional object inclusion, `obj-y` for always-descended directories, `clean-files` for generated artifacts, `targets` for generated build targets, and custom `quiet_cmd_*` / `cmd_*` rules with `$(call if_changed,...)` and `$(call if_changed_dep,...)`.

Key object mappings include `CONFIG_HDLC -> hdlc.o`, HDLC protocol helpers to `hdlc_raw.o`, `hdlc_raw_eth.o`, `hdlc_cisco.o`, `hdlc_fr.o`, `hdlc_ppp.o`, `hdlc_x25.o`, `CONFIG_C101 -> c101.o`, and other WAN hardware drivers such as `n2.o`, `wanxl.o`, `pci200syn.o`, `pc300too.o`, `farsync.o`, `ixp4xx_hss.o`, `fsl_qmc_hdlc.o`, `fsl_ucc_hdlc.o`, and `slic_ds26522.o`.

## Control Flow

During kbuild, enabled Kconfig symbols expand their matching `obj-*` lines and compile/link the corresponding objects. The `framer/` subdirectory is always included through `obj-y += framer/`, leaving its own Kconfig/object rules to decide content.

For wanXL, `wanxl.o` depends on a generated `wanxlfw.inc`. When `CONFIG_WANXL_BUILD_FIRMWARE=y`, the Makefile chooses either the current compiler/linker on m68k or `m68k-linux-gnu-` cross tools otherwise. It assembles `wanxlfw.S` to `wanxlfw.o`, links it as a raw binary at text address `0x1000` to `wanxlfw.bin`, then converts the binary into a C include array `wanxlfw.inc` via `hexdump` and `sed`. The generated files are listed in `targets`, and `wanxlfw.inc` is listed in `clean-files`.

## Dependencies

The Makefile depends on Kconfig symbols defined in the WAN Kconfig file and on kbuild's command-change tracking helpers. The optional firmware build depends on `m68k-linux-gnu-gcc`, `m68k-linux-gnu-ld`, or native m68k tools, plus `hexdump` and `sed`. The C101 entry depends on `CONFIG_C101`, which itself depends on `HDLC && ISA` in Kconfig.

## Integration Points

This file integrates WAN source files into the kernel build. In this work item, the key integration is `obj-$(CONFIG_C101) += c101.o`, connecting the C101 Kconfig symbol to the C101 source file. It also integrates the HDLC protocol layer that C101 uses through `alloc_hdlcdev()`, `register_hdlc_device()`, and generic HDLC transmit/ioctl hooks in `c101.c`. The firmware-generation rules integrate an assembly firmware source into the `wanxl.o` build.

## Risks

Generated firmware rules can fail when required m68k tools are absent, though they are gated by `CONFIG_WANXL_BUILD_FIRMWARE`. `wanxl.o` always has a dependency on `wanxlfw.inc`, so stale or missing generated/static firmware include handling must be correct outside the explicit rebuild case. Object mappings must stay synchronized with Kconfig symbol names; a mismatch silently omits a selected driver or builds an unintended object. Always descending into `framer/` means that subdirectory must remain build-clean even when most WAN drivers are disabled.

## Test/Build Signals

Build signals include `CONFIG_C101=m` producing `drivers/net/wan/c101.ko`, `CONFIG_HDLC=y/m` producing the generic HDLC object, and protocol symbols producing their respective modules/objects. Firmware rebuild testing should cover `CONFIG_WANXL_BUILD_FIRMWARE=y` on m68k and non-m68k architectures, verifying generated `wanxlfw.o`, `wanxlfw.bin`, and `wanxlfw.inc`, and `make clean` should remove `wanxlfw.inc`.
