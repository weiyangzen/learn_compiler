# Research: sources/linux/drivers/net/ethernet/emulex/benet/be_roce.h

## Purpose
- This header defines the ABI contract between the be2net Ethernet driver and the ocrdma RoCE driver.
- It describes the device information passed from NIC to RDMA, the RDMA callback table, exported registration APIs, shutdown event values, and the mailbox command hook available to RoCE.

## Important APIs/Data Structures
- `BE_ROCE_ABI_VERSION` is the version gate checked before the NIC calls ocrdma callbacks.
- `enum be_interrupt_mode` defines MSI-X, INTx, and MSI interrupt modes for the handoff structure.
- `MAX_MSIX_VECTORS` bounds the embedded vector list at 32 entries.
- `struct be_dev_info` carries mapped and unmapped doorbell information, DPP BAR information, PCI/netdev handles, MAC address, device family, interrupt mode, and MSI-X vector metadata.
- `struct ocrdma_driver` contains the RDMA driver's name, ABI version, add/remove callbacks, and optional state-change callback.
- `enum be_roce_event` currently defines `BE_DEV_SHUTDOWN`.
- Public APIs are `be_roce_register_driver()`, `be_roce_unregister_driver()`, and `be_roce_mcc_cmd()`.

## Control Flow
- The RDMA driver registers an `ocrdma_driver` table with `be_roce_register_driver()`.
- The Ethernet driver checks the ABI version and uses `struct be_dev_info` to pass adapter resources to `ocrdma_driver.add`.
- Later adapter shutdown or remove events are reflected through `state_change_handler` or `remove`.
- RoCE mailbox users call `be_roce_mcc_cmd()` with a netdev handle and WRB payload, expecting command status and extended status outputs.

## Dependencies
- Includes Linux PCI and net_device headers because the ABI directly passes `struct pci_dev *` and `struct net_device *`.
- Depends on `ETH_ALEN` for the MAC address field.
- Relies on `struct ocrdma_dev` as an opaque RDMA-side handle.

## Integration Points
- Consumed by `be_roce.c` to implement registration and adapter add/remove/shutdown handling.
- Included by Ethernet driver internals through `be.h`/sibling includes so `be_main.c` can call RoCE lifecycle hooks and map doorbell resources.
- Exposed to the ocrdma driver so it can register with be2net and issue mailbox commands through the NIC driver.

## Risks
- The ABI structure embeds fixed-size vector storage and raw kernel pointers, so both drivers must be built against the same definition and lifetime assumptions.
- `BE_ROCE_ABI_VERSION` is the only compatibility guard; adding fields without version handling risks silent memory layout mismatch.
- Doorbell addresses include both mapped and physical/unmapped forms; consumers must not mix MMIO virtual addresses with PCI resource addresses.
- `be_roce_mcc_cmd()` is declared here but implemented outside this file, so link coverage must ensure the mailbox bridge is present when RoCE support is enabled.

## Test/Build Signals
- Build signals include clean compilation for both be2net and ocrdma users and exported symbol resolution for the registration APIs and `be_roce_mcc_cmd()`.
- Runtime signals include ABI version match, populated `be_dev_info` fields at add time, valid MSI-X metadata when interrupt mode is MSI-X, and successful mailbox command status propagation through `be_roce_mcc_cmd()`.
