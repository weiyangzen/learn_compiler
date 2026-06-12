# Research: sources/linux/drivers/net/ethernet/emulex/benet/be_roce.c

## Purpose
- This file is the coordination layer between the be2net Ethernet driver and the separate ocrdma RoCE driver.
- It tracks Ethernet adapters that support RoCE, registers or unregisters the RDMA driver callbacks, and hands NIC PCI/netdev/doorbell/MSI-X information to ocrdma when both sides are available.

## Important APIs/Data Structures
- Global state is `ocrdma_drv`, `be_adapter_list`, and `be_adapter_list_lock`.
- `_be_roce_dev_add()` builds a `struct be_dev_info` from a `struct be_adapter` and calls `ocrdma_drv->add()`.
- `_be_roce_dev_remove()` calls `ocrdma_drv->remove()` when an RDMA device has been created.
- Exported registration APIs are `be_roce_register_driver()` and `be_roce_unregister_driver()`.
- NIC-facing APIs are `be_roce_dev_add()`, `be_roce_dev_remove()`, and `be_roce_dev_shutdown()`.

## Control Flow
- When the NIC driver has a RoCE-capable adapter, `be_roce_dev_add()` initializes the adapter list entry, adds it under the global mutex, and invokes `_be_roce_dev_add()`.
- `_be_roce_dev_add()` exits early if no ocrdma driver is registered or if the ABI version mismatches.
- For Skyhawk device `OC_DEVICE_ID5`, only MSI-X is accepted and PCI BAR 2 is passed as the DPP region. Other devices receive zero DPP address/length.
- The handoff populates PCI device, mapped doorbell base, unmapped RoCE doorbell region, doorbell page/total size, netdev pointer, MAC address, device family, and interrupt mode/vector list.
- When the ocrdma driver registers, `be_roce_register_driver()` stores the callback table and replays `_be_roce_dev_add()` for every already-present adapter.
- When the ocrdma driver unregisters, `be_roce_unregister_driver()` removes all active RDMA devices and clears the global driver pointer.
- Shutdown notifies the ocrdma state-change callback with `BE_DEV_SHUTDOWN` without removing the adapter from the list.

## Dependencies
- Includes `be.h` and `be_cmds.h` for `struct be_adapter`, chip/device helpers, MSI-X state, command constants, and adapter list entry fields.
- Depends on `be_roce.h` for `struct be_dev_info`, `struct ocrdma_driver`, ABI version, interrupt mode enums, and exported API declarations.
- Uses Linux list, mutex, PCI, net_device, module export, and device logging APIs.

## Integration Points
- Called from `be_main.c` probe/remove/shutdown and EEH paths so RDMA state follows Ethernet adapter lifecycle.
- Used by the ocrdma driver through exported symbols to register its callback table and discover existing adapters.
- Shares MSI-X vector allocation with the Ethernet driver: the Ethernet side reports the available vector list and start index while the RDMA side decides which vectors to consume.

## Risks
- The global `ocrdma_drv` is a singleton. A second registration fails with `-EINVAL`, and unregister clears the pointer without checking that the passed `drv` matches the registered one.
- `be_roce_dev_add()` unconditionally initializes and list-adds the adapter entry when RoCE is supported; callers must avoid duplicate adds for the same adapter.
- ABI mismatch disables RoCE silently except for a warning, so Ethernet still works while RDMA is unavailable.
- Device `OC_DEVICE_ID5` requires MSI-X; fallback to INTx prevents RoCE add even though Ethernet may continue.
- The vector list is capped at `MAX_MSIX_VECTORS`, so future hardware with more vectors must preserve that contract or extend the ABI.

## Test/Build Signals
- Build signals are successful export of `be_roce_register_driver()` and `be_roce_unregister_driver()` and successful inclusion of `be_roce.h` by both Ethernet and RDMA code.
- Runtime signals include successful ocrdma registration, `_be_roce_dev_add()` being replayed for already-probed adapters, non-NULL `adapter->ocrdma_dev` after add, remove callback execution at NIC remove/unregister, and shutdown state-change delivery.
- Negative signals to exercise include ABI mismatch warning, `OC_DEVICE_ID5` without MSI-X, duplicate registration returning `-EINVAL`, and removal with no active RDMA device.
