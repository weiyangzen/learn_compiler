# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_devlink.h

## Purpose

`hclgevf_devlink.h` declares the HNS3 VF devlink integration API and the private devlink data wrapper. It connects VF device lifecycle code to the devlink implementation in `hclgevf_devlink.c`.

## Important APIs and Data Structures

- Includes `hclgevf_main.h` for `struct hclgevf_dev`.
- `struct hclgevf_devlink_priv` contains a single back pointer, `struct hclgevf_dev *hdev`, stored in devlink private data.
- Public functions:
  - `hclgevf_devlink_init(struct hclgevf_dev *hdev)`
  - `hclgevf_devlink_uninit(struct hclgevf_dev *hdev)`

## Control Flow

This header has no executable flow. It establishes the initialization and teardown calls used by VF probe/remove logic. The implementation allocates/registers devlink and later unregisters/frees it.

## Dependencies

- Depends on VF main definitions through `hclgevf_main.h`.
- Implementation depends on Linux devlink APIs and VF NIC client/reset state.

## Integration Points

- VF probe path calls init after `hclgevf_dev` and required client state are ready.
- VF remove or probe-unwind path calls uninit before the VF device memory is freed.
- Devlink callbacks recover `hdev` through `hclgevf_devlink_priv`.

## Risks

- The private structure assumes exactly one VF device pointer per devlink instance; lifetime must outlive devlink callbacks.
- The header does not expose a null-safe teardown contract, so callers must sequence init/uninit carefully.

## Test and Build Signals

- Compile coverage should match prototypes with `hclgevf_devlink.c`.
- Runtime validation is devlink registration, firmware info reporting, reload operation, and clean unregister/free on remove.
