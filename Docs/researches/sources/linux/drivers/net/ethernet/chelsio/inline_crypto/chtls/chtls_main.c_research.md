# Research: sources/linux/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_main.c

## Purpose
This file is the CHTLS module and ULD entry point. It registers the Chelsio TLS ULD, registers a Linux `tls_toe_device`, installs TCP protocol overrides, manages per-adapter CHTLS devices, dispatches RX responses to CPL handlers, and handles SOL_TLS getsockopt/setsockopt.

## Important APIs/Data Structures
- `chtls_uld_info` registers the driver as `CXGB4_ULD_TLS`.
- `chtls_uld_add()` creates `struct chtls_dev` and its caches, queues, key map, and low-level info copy.
- `chtls_register_dev()` exposes the device through the TLS TOE layer.
- `chtls_uld_rx_handler()` dispatches packet gather-lists or immediate responses to `chtls_handlers[]`.
- `chtls_install_cpl_ops()` switches sockets to CHTLS protocol ops.
- `chtls_setsockopt()` and `chtls_getsockopt()` handle SOL_TLS key setup and TLS version reporting.

## Control Flow
Module init clones TCP protocol ops, installs CHTLS overrides, registers a listen notifier, and registers the ULD. Adapter add allocates `chtls_dev`, response skb caches, an abort helper skb, workqueue state, locks, and optional key map. Adapter up registers the TLS TOE device. RX handler converts Chelsio responses to skbs and dispatches by opcode. SOL_TLS setsockopt copies AES-GCM crypto info from userspace and calls `chtls_setkey()`.

## Dependencies
The file depends on Linux module, TCP, IPv6, TLS TOE, socket option, and skb APIs, plus Chelsio ULD and low-level adapter structures. It depends on `chtls_cm.c` for CPL handlers/listen logic, `chtls_io.c` for protocol I/O overrides, and `chtls_hw.c` for key programming.

## Integration Points
It is the top-level integration between Linux TLS TOE and Chelsio hardware. Listen start/stop is routed through a raw notifier so TLS hash/unhash callbacks can call CHTLS connection-manager code. `chtls_handlers[]` is external and used as the hardware CPL dispatch table.

## Risks
Device lifetime spans ULD state changes, TLS TOE krefs, list membership, response skb caches, and deferred work. RX dispatch assumes opcode handlers are present. SOL_TLS setsockopt validates TLS 1.2 AES-GCM 128/256 only; other versions or ciphers fail. Listen notifier allocation failures can leave sockets without hardware listen setup.

## Test/Build Signals
Build should produce a module with all CHTLS object files linked. Runtime signals include `tls_toe_register_device()` success, visible TLS TOE feature support when a port has `NETIF_F_HW_TLS_RECORD`, correct ULD RX dispatch, and successful TLS_RX/TLS_TX setsockopt for AES-GCM 128 and 256.
