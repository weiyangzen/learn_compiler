# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/mhi.h

## Purpose
This header exports the Wi-Fi 7 MHI controller configuration objects for QCN9274 and WCN7850-class devices.

## Important APIs/data structures
It declares `ath12k_wifi7_mhi_config_qcn9274` and `ath12k_wifi7_mhi_config_wcn7850`, both typed as `const struct mhi_controller_config`. These are implemented in `mhi.c` and selected by hardware params in `hw.c`.

## Control flow
The header has no control flow. It provides link-time visibility so hardware parameter tables can refer to the correct MHI configuration for a chip family.

## Dependencies
It relies on the MHI controller config type being visible to any translation unit that includes it through prior or indirect includes. The implementation includes the common ath12k MHI header before this wifi7 header.

## Integration points
`hw.c` uses the exported configs in `ath12k_wifi7_hw_params[]`; PCI-attached devices then pass those configs into the common MHI initialization path through the selected hardware params.

## Risks
The header does not include the MHI type definition itself, so include-order assumptions matter for independent users. Exporting only two configs means QCC2072 intentionally reuses WCN7850 config through hardware params rather than having a distinct symbol here.

## Test/build signals
Build coverage catches missing type visibility or mismatched extern definitions. Runtime MHI probe confirms that the selected exported config is accepted by the common MHI layer.
