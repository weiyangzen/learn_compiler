# Research: sources/linux/include/dt-bindings/interconnect/qcom,sm8750-rpmh.h

## Purpose
This header is the device-tree binding ID map for the Qualcomm SM8750 RPMh interconnect fabric. It gives DTS files stable numeric IDs for NoC masters and slaves so `interconnects` properties can refer to bandwidth paths without embedding raw provider indices.

## Important APIs/Data Structures
The file exports 120 preprocessor constants, split across repeated provider-local ID spaces. It contains 54 `MASTER_*` endpoint IDs and 66 `SLAVE_*` endpoint IDs. Representative endpoints are `MASTER_QSPI_0`, `MASTER_QUP_1`, `MASTER_QUP_3`, `MASTER_SDCC_4`, `MASTER_UFS_MEM`, `MASTER_USB3_0`, `SLAVE_A1NOC_SNOC`, `MASTER_QDSS_BAM`, `SLAVE_SERVICE_PCIE_ANOC`, `MASTER_A1NOC_SNOC`, `MASTER_A2NOC_SNOC`, `SLAVE_SNOC_GEM_NOC_SF`, among 120 exported constants/macros. The endpoint names cover fabric blocks such as QUP, UFS, USB, PCIE, LLCC, EBI, MNOC, SNOC, with display/camera or memory variants encoded directly in the macro names where present.

## Control Flow
There is no executable control flow. At dtc preprocessing time, board and SoC `.dts` files include this header, expand endpoint names in `interconnects = <&provider MASTER_* &provider SLAVE_*>` tuples, and pass the resulting cells to the kernel. At boot, the Qualcomm RPMh interconnect provider interprets those numeric cells according to its matching SoC topology tables.

## Dependencies
This header has no `#include` dependencies and only depends on the C preprocessor/device-tree compiler accepting ordinary integer macros. Its semantic dependency is the matching Qualcomm RPMh ICC provider data for Qualcomm SM8750; the numeric values must remain synchronized with that driver's node arrays and with binding YAML examples.

## Integration Points
The constants are consumed by Qualcomm SM8750 device trees for peripherals such as QUP, UFS, USB, PCIe, display, camera, LPASS, CDSP, LLCC, and DDR paths. They integrate with the generic Linux interconnect framework through phandle arguments and with RPMh firmware through the provider driver's mapping from binding IDs to BCM/voter resources.

## Risks
The same small integers are reused in different provider domains, so a value is meaningful only with the correct interconnect phandle. Renumbering or deleting a macro is an ABI break for existing device trees. Copying an endpoint from a neighboring Qualcomm SoC header can silently bind to the wrong path because names are similar while topology and provider-local numbering differ.

## Test/Build Signals
Useful signals are `make dtbs_check` for Qualcomm SM8750 boards, dtc preprocessing of every DTS that includes this file, and boot-time interconnect probe logs without unresolved endpoint IDs. Runtime validation should exercise bandwidth votes for high-traffic devices using these IDs, especially display, camera, storage, USB, PCIe, and memory paths.
