# Research: sources/linux/include/linux/intel-ish-client-if.h

## Purpose
Defines the client-driver interface for Intel Integrated Sensor Hub Transport Protocol (ISHTP).

## Important APIs/Data Structures
Includes connection-state enum, `struct ishtp_cl_driver`, message/ring-buffer structures, driver register/unregister, event callback registration, device accessors, client allocate/link/connect/disconnect/send/queue APIs, client data, ring sizes, firmware client lookup, and hardware reset.

Structures: `struct ishtp_cl_device`, `struct ishtp_device`, `struct ishtp_cl`, `struct ishtp_fw_client`, `struct ishtp_cl_driver`, `struct ishtp_msg_data`, `struct ishtp_cl_rb`, `struct device`, `struct workqueue_struct`.
Enums: `enum cl_state`.
Typedefs: `ishtp_print_log`.
Representative macros/constants: `_INTEL_ISH_CLIENT_IF_H_`.
Representative prototypes/inlines: `int (*probe)(struct ishtp_cl_device *dev);`; `void (*remove)(struct ishtp_cl_device *dev);`; `int (*reset)(struct ishtp_cl_device *dev);`; `void ishtp_cl_driver_unregister(struct ishtp_cl_driver *driver);`; `void (*read_cb)(struct ishtp_cl_device *));`; `bool ishtp_wait_resume(struct ishtp_device *dev);`; `ishtp_print_log ishtp_trace_callback(struct ishtp_cl_device *cl_device);`; `void ishtp_cl_free(struct ishtp_cl *cl);`; `int ishtp_cl_link(struct ishtp_cl *cl);`; `void ishtp_cl_unlink(struct ishtp_cl *cl);`.

## Control Flow
A client driver registers with GUID/name match data, probes an ISHTP client device, allocates and connects a client, sends/receives buffers through ring queues and callbacks, then disconnects/unlinks on removal or reset.

## Dependencies
- Direct includes: `linux/device.h`, `linux/mod_devicetable.h`.

## Integration Points
Connects auxiliary/device-model style ISHTP devices, firmware clients, workqueues, PCI parent devices, and sensor hub client drivers.

## Risks
Connection state and ring-buffer ownership are explicit. Incorrect recycle, disconnect, or reset handling can leak receive buffers or send on a dead firmware connection.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
