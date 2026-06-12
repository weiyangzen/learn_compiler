# Research: sources/linux/drivers/media/platform/mediatek/mdp/mtk_mdp_vpu.c

## Purpose
Implements AP-side VPU IPI registration, message sending, acknowledgement handling, and per-context VPU lifecycle for the legacy MDP driver.

## Important APIs/Data Structures
Public APIs are `mtk_mdp_vpu_register`, `mtk_mdp_vpu_init`, `mtk_mdp_vpu_deinit`, and `mtk_mdp_vpu_process`. It uses `struct mtk_mdp_vpu`, `struct mdp_ipi_init`, `struct mdp_ipi_comm`, and `struct mdp_ipi_comm_ack`.

## Control Flow
Registration installs `mtk_mdp_vpu_ipi_handler` for `IPI_MDP`. Init sends `AP_MDP_INIT`; the ack handler maps the VPU instance address to AP virtual `vsi`. Process/deinit send common messages with the stored VPU instance address. All sends are serialized by the device `vpulock`.

## Dependencies
Depends on MediaTek VPU APIs: `vpu_ipi_register`, `vpu_ipi_send`, and `vpu_mapping_dm_addr`, plus context/device state from `mtk_mdp_core.h`.

## Integration Points
`mtk_mdp_m2m_open` registers firmware once; `streamon` initializes the per-context VPU instance; the worker sends process; release sends deinit.

## Risks
Ack handling trusts `ap_inst` from firmware to recover the kernel object. `vpu->failure` is asynchronous state updated by the handler; callers convert nonzero failure to `-EINVAL`.

## Test/Build Signals
Successful VPU registration, init ack with valid `vsi`, zero process status, and deinit ack are key runtime signals. IPI send failures are logged with status values.
