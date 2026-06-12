# Research: sources/linux/drivers/slimbus/qcom-ngd-ctrl.c

## Purpose
Implements the Qualcomm SLIMbus NGD controller driver. It binds a parent NGD controller and child NGD platform device, registers a `slim_controller`, drives NGD message queues through DMA, and coordinates ADSP/LPASS availability through QMI, SSR notifiers, PDR, and runtime PM.

## Important APIs/data structures
Key private types are `struct qcom_slim_ngd_ctrl`, which owns the SLIMbus controller, framer, QMI state, DMA channels, work items, locks, and power state, and `struct qcom_slim_ngd_dma_desc`, which tracks one DMA-backed message slot. Public integration is through `slim_controller` callbacks: `xfer_msg`, `get_laddr`, and `enable_stream`. QMI request/response encodings use `qmi_elem_info` tables for select-instance and power messages.

## Control flow
`qcom_slim_ngd_ctrl_probe()` maps registers, requests the IRQ, registers SSR/PDR callbacks, initializes controller callbacks, and creates a child `qcom,slim-ngd` device from DT. The child probe enables runtime PM, watches for the SLIMbus QMI service, and creates workers. When QMI/PDR says the service is up, `qcom_slim_ngd_enable()` initializes QMI, powers the device, and registers the SLIMbus controller. Transfers allocate a TX queue slot, assemble the SLIMbus header/payload, post a DMA transfer, and optionally wait for a response completion filled by RX DMA callbacks.

## Dependencies
Depends on Linux SLIMbus core internals, DMAengine, platform/OF APIs, runtime PM, QMI, Qualcomm SSR notifier, and PDR. It includes `slimbus.h` for transaction helpers and framework data structures.

## Integration points
The driver is selected by OF compatibles `qcom,slim-ngd-v1.5.0` and `qcom,slim-ngd-v2.1.0`. It registers `qcom,slim-ngd-ctrl` as the module platform driver and dynamically registers the child `qcom,slim-ngd` driver. It exposes stream behavior to the SLIMbus stream core through `enable_stream`, reports device absence on SSR, and resolves child devices through `of_slim_get_device()`.

## Risks
The TX ring has a fixed 32-descriptor depth and returns `-ENOMEM` when full. DMA setup error paths release channels unevenly in some partial-init cases. Power transitions are distributed across runtime PM, QMI, PDR, and SSR locks, so ordering regressions can strand the controller in `DOWN` or `ASLEEP`. Message rewriting for connect/disconnect commands mutates `txn` fields in place, which can surprise callers if reused after an error.

## Test/build signals
Build coverage requires SLIMbus, Qualcomm QMI/PDR, DMAengine, and OF/platform support. Runtime signals are controller registration logs, QMI timeout/error messages, capability exchange completion, and DMA TX timeout logs. Useful tests include SSR restart during active streams, runtime suspend/resume, logical-address query, and stream enable with several rates/ports.
