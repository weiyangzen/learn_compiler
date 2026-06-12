# Research: sources/linux/drivers/soc/qcom/rpm-proc.c

## Purpose
`rpm-proc.c` is a small platform driver representing the Qualcomm RPM processor/subsystem node. It optionally registers an SMD edge described by a child `"smd-edge"` node and then populates child devices under the RPM node.

## Important APIs/Data Structures
There is no custom persistent structure. The platform driver stores a `struct qcom_smd_edge *` as driver data when an SMD edge is registered. The key functions are `rpm_proc_probe()` and `rpm_proc_remove()`.

## Control Flow
Probe looks for a child node named `"smd-edge"`. If present, it calls `qcom_smd_register_edge()` and stores the resulting edge for cleanup. It then calls `devm_of_platform_populate()` to instantiate all child platform devices. If child population fails after edge registration, the edge is unregistered before returning the error. Remove retrieves the stored edge and unregisters it if present.

## Dependencies
The file depends on OF platform population, platform devices, modules, and `linux/rpmsg/qcom_smd.h`. It does not directly depend on the other listed files, but it can indirectly enable `smd-rpm.c` and child RPM devices by creating the SMD edge and child devices.

## Integration Points
The OF compatible is `"qcom,rpm-proc"`. The child `"smd-edge"` node connects RPM to the Qualcomm SMD transport, while other children are populated as normal platform devices. The driver is registered with `arch_initcall`, making it available early enough for RPM-dependent devices.

## Risks
Failure to register the SMD edge prevents probe and therefore child device creation. If there is no `"smd-edge"` child, the driver still populates children, supporting configurations that do not require SMD edge setup. Cleanup is simple, but ordering matters: devm child devices are managed by the core, while the manually registered SMD edge is explicitly unregistered.

## Test/Build Signals
The driver uses `arch_initcall(rpm_proc_init)` and an OF module table for `"qcom,rpm-proc"`. Build coverage needs QCOM SMD rpmsg headers. Runtime signals are successful SMD edge registration when a child exists and successful child-device population. There are no debugfs files or self-tests.
