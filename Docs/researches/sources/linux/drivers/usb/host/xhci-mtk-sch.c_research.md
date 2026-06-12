# Research: sources/linux/drivers/usb/host/xhci-mtk-sch.c

## Purpose

This file implements MediaTek-specific periodic endpoint bandwidth scheduling for xHCI. It computes microframe offsets and endpoint context reserved fields for interrupt and isochronous endpoints, especially for full-speed and low-speed devices behind transaction translators.

## Important APIs and data structures

- Public scheduler lifecycle: `xhci_mtk_sch_init()` and `xhci_mtk_sch_exit()`.
- Public endpoint/bandwidth hooks: `xhci_mtk_add_ep()`, `xhci_mtk_drop_ep()`, `xhci_mtk_check_bandwidth()`, and `xhci_mtk_reset_bandwidth()`.
- Internal endpoint state: `struct mu3h_sch_ep_info` is allocated by `create_sch_ep()` and populated by `setup_sch_info()`.
- Internal bandwidth domains: `struct mu3h_sch_bw_info` entries live in `mtk->sch_array`, with separate SS IN/OUT domains and USB2 domains.
- TT state: `struct mu3h_sch_tt` tracks FS/LS per-microframe, per-frame, and IN start-split usage for devices behind hubs.
- Endpoint context reserved-field macros: `EP_BPKTS()`, `EP_BCSCOUNT()`, `EP_BBM()`, `EP_BOFFSET()`, and `EP_BREPEAT()`.

## Control flow

Initialization allocates `mtk->sch_array` based on USB3 port count times two plus USB2 port count, initializes the pending bandwidth-check list, and initializes the endpoint hash. `xhci_mtk_add_ep()` first calls generic `xhci_add_endpoint()`, then `add_ep_quirk()` creates scheduler state for periodic endpoints that need software scheduling. Endpoints that do not need scheduling, including FS/LS devices not behind an external TT, still get `BPKTS=1` for periodic context programming.

`setup_sch_info()` decodes the xHCI endpoint context and USB speed/type into ESIT, packet count, burst mode, repeat flag, CS count, and a per-microframe bandwidth budget table. `xhci_mtk_check_bandwidth()` iterates the pending list, calls `check_sch_bw()`, writes MediaTek scheduling fields into endpoint context reserved words, and finally delegates to generic `xhci_check_bandwidth()`. If generic bandwidth succeeds, the pending list is cleared.

Scheduling chooses offsets differently by topology. HS/SS/SSP endpoints use `alloc_sch_microframes()` to find the offset with the lowest worst-case domain bandwidth under the speed boundary. FS/LS endpoints behind TT use `alloc_sch_portion_of_frame()`, which checks split-transaction rules, start-split/complete-split placement, FS/LS payload limits, frame limits, SS overlap, and HS bus bandwidth before choosing an offset. Drop/reset paths destroy scheduler endpoints, unload their bandwidth, and free TT structures when no endpoints remain.

## Dependencies

The file depends on `xhci.h` and `xhci-mtk.h` for xHCI context helpers and MediaTek-private scheduler structures. It uses USB endpoint descriptor helpers, TT data from `struct usb_device`, kernel lists and hash tables, and generic xHCI endpoint/check/reset bandwidth APIs.

## Integration points

MediaTek xHCI platform code installs these hooks instead of the generic add/drop/check/reset bandwidth operations. The scheduler writes vendor-specific values into `ep_ctx->reserved[0]` and `ep_ctx->reserved[1]`, so it must run before configure-endpoint commands are issued. It also uses `udev->tt->hcpriv` to store per-TT scheduler data shared across devices behind the same hub.

## Risks

Bandwidth math is dense and speed/topology-specific. Errors can cause `-ENOSPC` for valid configurations or oversubscribe microframes. TT `hcpriv` allocation/free must handle single-TT and multi-TT hubs without leaking or freeing active state. Endpoint hash keys use the endpoint pointer. Context reserved fields are hardware/vendor-specific, so bit packing must match MediaTek xHCI expectations. In this snapshot, duplicated source lines appear in `setup_sch_info()` and `update_sch_tt()`, which are build-review signals.

## Test/build signals

Build requires MediaTek xHCI support and the private structures from `xhci-mtk.h`. Runtime signals include successful initialization of scheduler domains, correct enumeration of periodic HS/SS endpoints, successful scheduling of FS/LS devices behind single-TT and multi-TT hubs, expected `-ENOSPC` when bandwidth limits are exceeded, correct endpoint context reserved field values, and clean cleanup on endpoint drop or failed bandwidth check.
