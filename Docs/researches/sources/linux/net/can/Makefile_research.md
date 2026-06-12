# Research: sources/linux/net/can/Makefile

## Purpose
This Makefile maps PF_CAN core and protocol Kconfig symbols to their object files. It builds the CAN core, optional proc support, raw sockets, Broadcast Manager, gateway/router, J1939, and ISO-TP modules.

## Important APIs/data structures
Key build variables are `obj-$(CONFIG_CAN) += can.o`, `can-y := af_can.o`, `can-$(CONFIG_PROC_FS) += proc.o`, and protocol composites such as `can-raw-y := raw.o`, `can-bcm-y := bcm.o`, `can-gw-y := gw.o`, and `can-isotp-y := isotp.o`.

## Control flow
Kbuild first includes `can.o` when `CONFIG_CAN` is enabled and composes it from `af_can.o` plus optional `proc.o`. Each protocol symbol adds a separate module or built-in object. `CONFIG_CAN_J1939` delegates into the `j1939/` subdirectory.

## Dependencies
Dependencies are declared in `net/can/Kconfig` and the sourced J1939 Kconfig. This Makefile assumes those symbols are already valid for the selected kernel configuration.

## Integration points
It connects the CAN network-layer Kconfig to implementation files in the same directory and the J1939 subdirectory. The object names determine the module names expected by userspace and module autoloading.

## Risks
Changing composite object names can break module naming or omit source files from built-in CAN support. Optional `proc.o` must remain tied to `CONFIG_PROC_FS`. J1939 subdirectory inclusion must stay aligned with the sourced Kconfig symbol.

## Test/build signals
Build signals include `make M=net/can`, modular and built-in CAN configs, `CONFIG_PROC_FS` on/off, and each protocol selected independently. Expected artifacts include `can.o`, `can-raw.o`, `can-bcm.o`, `can-gw.o`, `j1939/`, and `can-isotp.o` only when their symbols are enabled.
