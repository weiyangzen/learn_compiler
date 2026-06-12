# Research: sources/linux/drivers/bluetooth/btqcomsmd.c

## Purpose
Implements a Qualcomm Bluetooth transport over WCNSS SMD/RPMsg channels. It is a thin adapter that converts RPMsg ACL/command channels into an HCI device and delegates Qualcomm-specific BDADDR programming to the shared QCA helper layer.

## Important APIs/data structures
- `struct btqcomsmd` stores the HCI device and the two RPMsg endpoints (`acl_channel` and `cmd_channel`).
- Receive helpers: `btqcomsmd_recv()`, `btqcomsmd_acl_callback()`, and `btqcomsmd_cmd_callback()`.
- Transmit and lifecycle hooks: `btqcomsmd_send()`, `btqcomsmd_open()`, `btqcomsmd_close()`, `btqcomsmd_setup()`, and `btqcomsmd_set_bdaddr()`.
- Platform lifecycle is handled by `btqcomsmd_probe()` and `btqcomsmd_remove()`.

## Control flow
- Probe allocates the transport object, retrieves the parent WCNSS context, opens two named channels (`APPS_RIVA_BT_ACL` and `APPS_RIVA_BT_CMD`), allocates an HCI device, installs send/setup/set_bdaddr callbacks, and registers the device.
- RX arrives through RPMsg callbacks, increments byte counters, allocates an HCI SKB with `GFP_ATOMIC`, tags it as ACL data or event data, and forwards it to `hci_recv_frame()`.
- TX dispatches by HCI packet type. ACL frames go to the ACL endpoint, HCI command frames go to the command endpoint, and unsupported packet types fail with `-EILSEQ`.
- `setup()` issues `HCI_OP_RESET` and then sets `HCI_QUIRK_USE_BDADDR_PROPERTY` because these devices do not store a persistent address.
- `set_bdaddr()` reuses `qca_set_bdaddr_rome()` and then sleeps briefly because firmware becomes unresponsive immediately after that command.
- Remove unregisters/frees the HCI device and destroys both RPMsg endpoints.

## Dependencies
- Linux platform-driver and RPMsg APIs plus Qualcomm WCNSS channel helpers from `<linux/soc/qcom/wcnss_ctrl.h>`.
- Bluetooth HCI core for SKB allocation, frame delivery, and reset/setup flows.
- Shared Qualcomm helper `qca_set_bdaddr_rome()` from `btqca.c`.

## Integration points
- Registers as a platform driver matched on `qcom,wcnss-bt`.
- Bridges a parent Qualcomm WCNSS controller instance to the generic HCI core.
- Uses the shared Qualcomm setup layer only for BDADDR programming; the rest of setup is intentionally minimal.

## Risks
- The driver assumes only ACL data and HCI commands need transport endpoints; any other packet type is rejected outright.
- `btqcomsmd_recv()` always allocates a fresh SKB in interrupt context, so memory pressure directly turns into RX loss.
- The post-BDADDR sleep is a timing workaround rather than a protocol acknowledgment, so firmware behavior changes could invalidate it.

## Test/build signals
- Build signals include the OF match table and `module_platform_driver()` registration.
- Runtime success signals include both RPMsg channels opening, `HCI_OP_RESET` succeeding during setup, and HCI registration completing.
- Runtime failure signals include endpoint-open errors, failed `rpmsg_send()` calls, SKB allocation failures, or `qca_set_bdaddr_rome()` errors.
