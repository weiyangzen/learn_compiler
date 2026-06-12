# Research: sources/linux/drivers/power/sequencing/pwrseq-pcie-m2.c

## Purpose
Implements a power sequencing provider for PCIe M.2 M-key and E-key connectors, managing connector regulators, W_DISABLE GPIOs, PCIe/UART targets, and dynamic serdev creation for Qualcomm WCN7850 Bluetooth.

## Important APIs/Data Structures
Key structures are `struct pwrseq_pcie_m2_pdata` and `struct pwrseq_pcie_m2_ctx`. Important unit/target data defines `regulators-enable`, `pcie-enable`, and `uart-enable` units and `pcie`/`uart` targets. Main functions include `pwrseq_pcie_m2_match`, serdev helpers `pwrseq_m2_pcie_create_bt_node`, `pwrseq_pcie_m2_create_serdev`, `pwrseq_pcie_m2_remove_serdev`, PCI notifier `pwrseq_m2_pcie_notify`, and probe/remove.

## Control Flow
Probe gets all regulators from the connector node, obtains optional `w-disable1` and `w-disable2` GPIOs initially asserted, builds a `pwrseq_config`, registers the pwrseq provider, and conditionally registers a PCI bus notifier for E-key connectors that also expose UART. Consumer matching walks OF graph endpoints and matches remote endpoint parents to the consumer device node. Power-on enables regulators first, then deasserts the appropriate W_DISABLE GPIO and waits 50 ms for E-key devices. When a matching QCOM WCN7850 PCI device appears, the notifier can create a Bluetooth child node and serdev device dynamically.

## Dependencies
Depends on OF graph APIs, OF dynamic changesets, PCI bus notifiers, serdev, regulator bulk APIs, GPIO descriptors, pwrseq provider APIs, platform devices, and QCOM PCI IDs.

## Integration Points
Selected by `POWER_SEQUENCING_PCIE_M2`; it exposes `pcie` and optionally `uart` pwrseq targets to PCIe and Bluetooth consumers associated with the M.2 connector graph. It bridges discoverable PCIe enumeration to non-discoverable UART/serdev Bluetooth creation.

## Risks
Dynamic DT node creation and serdev lifetime are delicate; changesets must be reverted on all failure/remove paths. The 50 ms post-enable delay is a broad workaround for devices that cannot be identified before enumeration. Notifier registration must only occur for connectors with the expected graph topology, and regulator bulk memory is manually freed.

## Test/Build Signals
Build requires OF, PCI, SERIAL_DEV_BUS, and OF_DYNAMIC. Runtime tests should cover M-key and E-key compatibles, graph matching for PCIe/UART consumers, regulator/GPIO sequencing, WCN7850 PCI add/remove notifier behavior, serdev node creation/removal, and error unwinds from changeset or serdev failures.
