# Research: sources/linux/net/bluetooth/hci_sysfs.c

## Purpose

`hci_sysfs.c` provides the Linux device-model/sysfs integration for Bluetooth HCI hosts and HCI connections. It defines the shared `bluetooth` class, initializes host and link `struct device` instances, exposes a host reset sysfs attribute, and handles reference-counted release paths for HCI devices and connections.

## Important APIs and Data Structures

- `static const struct class bt_class` declares the `bluetooth` class.
- `bt_link` is a `struct device_type` for connection devices. Its release callback frees the containing `struct hci_conn`.
- `bt_host` is a `struct device_type` for HCI host devices. Its release callback either calls `hci_release_dev()` for unregistering devices or frees the `hci_dev` directly.
- `hci_conn_init_sysfs()`, `hci_conn_add_sysfs()`, and `hci_conn_del_sysfs()` initialize, register, and unregister per-connection devices.
- `hci_init_sysfs()` initializes the HCI host device and pins the module while the device exists.
- `reset_store()` implements a write-only `reset` device attribute that invokes `hdev->reset` when available.
- `bt_sysfs_init()` and `bt_sysfs_cleanup()` register and unregister the Bluetooth class.

## Control Flow

For a connection, `hci_conn_init_sysfs()` assigns device type, class, and parent to the HCI device, then calls `device_initialize()`. `hci_conn_add_sysfs()` names the device as `<hdev->name>:<handle>` and calls `device_add()` unless it is already registered. `hci_conn_del_sysfs()` either drops the initialized-but-unregistered device reference with `put_device()` or moves any child devices away before `device_unregister()`.

For a host, `hci_init_sysfs()` assigns the host device type and Bluetooth class, increments the module reference, and initializes the embedded device. When the device is released, `bt_host_release()` chooses `hci_release_dev()` for unregister flow or `kfree()` otherwise, then releases the module reference.

Class lifetime is controlled at Bluetooth subsystem init/cleanup by `bt_sysfs_init()` and `bt_sysfs_cleanup()`.

## Dependencies

- Linux device model APIs: `struct class`, `struct device`, `struct device_type`, `device_initialize()`, `device_add()`, `device_unregister()`, `device_is_registered()`, `device_find_any_child()`, `device_move()`, and sysfs attribute macros.
- Bluetooth core types and conversion helpers such as `struct hci_dev`, `struct hci_conn`, `to_hci_dev()`, `to_hci_conn()`, `hci_dev_test_flag()`, and `hci_release_dev()`.
- Module reference accounting through `__module_get()` and `module_put()`.

## Integration Points

- Host devices appear under the `bluetooth` class and become parents for connection devices.
- The host `reset` sysfs attribute integrates with optional transport-level `hdev->reset` callbacks.
- Connection devices can parent protocol or transport child devices, so deletion explicitly detaches children before unregistering the connection device.
- Release behavior depends on the HCI unregister flag, tying sysfs lifetime to core HCI device unregister semantics.

## Risks

- Device-model reference counting is strict. Calling `device_unregister()` on a device that was never successfully added would be wrong, so the file has a separate `put_device()` path.
- Connection children must be moved before unregistering a connection device; otherwise dangling parent relationships can outlive the connection.
- `bt_host_release()` must match allocation and unregister state. Incorrect `HCI_UNREGISTER` handling could free via the wrong path or leak the module reference.
- `reset_store()` trusts the transport reset callback to serialize its own hardware state transitions.

## Test and Build Signals

- Build requires Bluetooth HCI core and sysfs/device-model support.
- Runtime signals include `/sys/class/bluetooth` registration, host device creation, connection child device creation named by HCI handle, and clean removal without device reference warnings.
- Writing to the host `reset` attribute should call the driver reset callback when present and return the input byte count.
- Useful failure signals are `failed to register connection device`, device core warnings on unregister, or module reference leaks on HCI device teardown.
