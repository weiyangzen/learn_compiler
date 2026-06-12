# Research: sources/linux/drivers/interconnect/qcom/glymur.c

## Purpose
`glymur.c` is a Qualcomm RPMH NoC descriptor driver for Glymur platforms, with compatibility adjustments for Mahua variants. It defines the node/BCM/provider data used by the common RPMH interconnect implementation.

## Important APIs/Data Structures
The file contains many `struct qcom_icc_node` definitions, `struct qcom_icc_bcm` groups, regmap configurations for NoC blocks, node arrays, BCM arrays, and `struct qcom_icc_desc` descriptors. The local probe wrapper is `glymur_qnoc_probe()`.

## Control Flow
The platform driver registers at core init. `glymur_qnoc_probe()` mutates selected static descriptors for Mahua-compatible devices, such as channel counts, bus widths, and NULLing unsupported PCIe/WLAN nodes, then calls `qcom_icc_rpmh_probe()`. Removal uses `qcom_icc_rpmh_remove()`.

## Dependencies
The file depends on `dt-bindings/interconnect/qcom,glymur-rpmh.h`, `icc-rpmh.h`, `bcm-voter.h`, OF/platform APIs, and `device_is_compatible()` from property helpers.

## Integration Points
The OF table binds numerous block compatibles including aggre NOCs, CNOCs, HSCNOC, LPASS, MC virtual, MMSS, NSINOC, NSP, OOBM, PCIe east/west NOCs, and system NOC. Mahua-compatible strings reuse Glymur descriptors with targeted mutations before common probe.

## Risks
The Mahua adjustments mutate static global descriptor data, so multiple probes of different compatible variants in one boot could interact if shared descriptors are reused. NULLing nodes relies on the common RPMH probe accepting sparse node arrays. As with Eliza, descriptor correctness is critical and mostly validated only at runtime.

## Test/Build Signals
Build requires `CONFIG_INTERCONNECT_QCOM_GLYMUR`. Runtime testing should cover both `qcom,glymur-*` and `qcom,mahua-*` compatibles, especially paths affected by channel/buswidth changes and NULLed PCIe or WLAN nodes.
