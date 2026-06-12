# Research: sources/linux/drivers/i2c/i2c-core-base.c

## Purpose

This is the main Linux I2C core implementation. It owns I2C bus registration, client creation and removal, driver registration, transfer dispatch, adapter locking, address validation, firmware timing parsing, bus recovery, host-notify IRQ support, sysfs instantiation, and core initialization.

## Important APIs/Data Structures

- `i2c_bus_type`, `i2c_client_type`, and `i2c_adapter_type` define the driver-model surface for I2C clients and adapters.
- `core_lock` and `i2c_adapter_idr` serialize adapter registry operations and bus-number allocation.
- Exported registration APIs include `i2c_add_adapter`, `i2c_add_numbered_adapter`, `devm_i2c_add_adapter`, `i2c_del_adapter`, `i2c_register_driver`, and `i2c_del_driver`.
- Client APIs include `i2c_new_client_device`, `i2c_unregister_device`, `i2c_new_dummy_device`, `devm_i2c_new_dummy_device`, `i2c_new_ancillary_device`, `i2c_find_device_by_fwnode`, and `i2c_client_get_device_id`.
- Transfer APIs include `i2c_transfer`, `__i2c_transfer`, `i2c_transfer_buffer_flags`, `i2c_get_device_id`, `i2c_new_scanned_device`, and DMA buffer helpers.
- Recovery support centers on `struct i2c_bus_recovery_info`, GPIO/pinctrl helpers, and `i2c_generic_scl_recovery`.

## Control Flow

- `postcore_initcall(i2c_init)` registers the I2C bus, creates debugfs state, installs the dummy driver, and attaches OF/ACPI reconfiguration notifiers when enabled.
- Adapter addition allocates or reserves an ID, initializes locks and runtime PM state, registers the adapter device, sets up host-notify IRQs, SMBus alert support, recovery, OF/ACPI/static board devices, then notifies registered I2C drivers.
- Adapter removal reverses integration in phases: ACPI opregion removal, driver notification, userspace-created client cleanup, child client cleanup, runtime PM and host-notify teardown, debugfs removal, device unregister, IDR removal, and device-struct clearing.
- Driver registration binds the `struct i2c_driver` to `i2c_bus_type`, registers it with the driver core, then walks existing adapters for legacy detect callbacks.
- `i2c_transfer` locks the adapter segment through `__i2c_lock_bus_helper`, then calls `__i2c_transfer`, which checks suspend state, validates adapter quirks, emits tracepoints, retries on arbitration loss, and dispatches to normal or atomic master transfer callbacks.

## Dependencies

- Core kernel subsystems: driver model, IDR, mutexes, rtmutexes, completions, runtime PM, debugfs, IRQ domains, GPIO descriptors, pinctrl, firmware properties, tracepoints, and module infrastructure.
- Firmware/device population helpers from OF and ACPI are called through `of_i2c_register_devices`, `i2c_acpi_register_devices`, and opregion helpers declared in `i2c-core.h`.
- SMBus and slave adjuncts integrate via `i2c_setup_smbus_alert`, `i2c_handle_smbus_host_notify`, and exported transfer helpers consumed by SMBus emulation and mux drivers.

## Integration Points

- Bus-controller drivers publish hardware with `i2c_add_adapter` or `i2c_add_numbered_adapter`; client drivers bind through `i2c_register_driver`.
- Device-tree, ACPI, static board info, and sysfs `new_device` all converge on `i2c_new_client_device`.
- `/dev/i2c-*` and mux infrastructure depend on `i2c_adapter_type`, `i2c_for_each_dev`, adapter lookup APIs, and transfer helpers.
- Host notify maps SMBus host-notify events into a per-adapter IRQ domain, letting client drivers receive notifications as IRQs.
- Tracepoints are controlled by `i2c_transfer_trace_reg` and `i2c_transfer_trace_unreg`.

## Risks

- Adapter lifetime is delicate because `i2c_del_adapter` waits for device release and then zeroes `adap->dev`; users must not hold stale adapter-device assumptions after deletion.
- Address-busy checks must walk mux parents and children correctly or sysfs/client instantiation can conflict across mux topologies.
- Transfer paths differ between normal and atomic system states; missing atomic callbacks can return `-EAGAIN` or warn late in shutdown paths.
- The quirk checker can reject valid-looking transfers if controller-specific limits are set; callers must interpret `-EOPNOTSUPP` as a bus limitation.
- Recovery GPIO/pinctrl setup is firmware-sensitive and may defer probing or silently disable recovery when resources are incomplete.

## Test/Build Signals

- Build coverage requires the core object to compile with optional OF, ACPI, GPIO, pinctrl, SMBus, and trace configurations.
- Runtime registration signal: adapters appear as `i2c-N` devices, debugfs per-adapter directories are created, and OF/ACPI child clients instantiate.
- Transfer signal: `i2c_transfer` tracepoints and adapter retry behavior show message dispatch and arbitration-loss handling.
- Teardown signal: adapter removal should unregister clients, userspace-created devices, debugfs entries, and host-notify IRQ domains without leaked references.
