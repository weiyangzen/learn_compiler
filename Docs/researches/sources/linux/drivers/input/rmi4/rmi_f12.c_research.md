# Research: sources/linux/drivers/input/rmi4/rmi_f12.c

## Purpose
Implements Synaptics RMI4 Function 12, a descriptor-based 2-D touch sensor function. It reads register descriptors to discover query, control, and data layouts dynamically and reports object-based multitouch data.

## Important APIs/Data Structures
`struct f12_data` embeds `struct rmi_2d_sensor`, platform data, register descriptors, pointers/offsets for data registers 1, 5, 6, 9, and 15, and absolute/relative IRQ masks. `enum rmi_f12_object_type` maps F12 object classifications to common RMI 2-D object types. Important functions are `rmi_f12_read_sensor_tuning()`, `rmi_f12_process_objects()`, `rmi_f12_write_control_regs()`, `rmi_f12_probe()`, `rmi_f12_config()`, and `rmi_f12_attention()`.

## Control Flow
Probe verifies that register descriptors are present, allocates per-function data plus IRQ masks, reads query/control/data descriptors, computes packet size, reads sensor tuning from control 8, discovers which data registers are reported, allocates tracking/object arrays, and configures the input device. Config enables absolute IRQs when absolute reporting is active, clears relative IRQs, and applies dribble control when supported. Attention copies prefetched attention data or reads from the F12 data address, processes data1 objects into common 2-D objects, and syncs an MT frame.

## Dependencies
Depends on RMI descriptor helpers (`rmi_read_register_desc`, `rmi_get_register_desc_item`, descriptor offset/size helpers), RMI bus I/O, input MT APIs, and `rmi_2d_sensor` helpers. Device-tree/platform tuning is consumed through `rmi_2d_sensor_of_probe()` or `rmi_device_platform_data`.

## Integration Points
The handler `rmi_f12_handler` binds function `0x12`. It shares the core RMI input device, uses IRQ positions adjacent to the function's base IRQ for abs/rel masks, and adapts data offsets depending on whether the transport supplies HID-style attention data.

## Risks
Descriptor parsing controls every data offset; wrong descriptor content or unsupported descriptor combinations can lead to dropped events or bad object decoding. Relative data9 is discovered but config currently clears relative IRQs unconditionally. The tuning code assumes control 8 is no larger than a fixed 15-byte buffer.

## Test/Build Signals
Build signals are the `rmi_f12_handler` symbol and dependencies on RMI register-descriptor helpers. Runtime tests should include descriptor-present probe failure paths, control 8 tuning, object types for finger/stylus/palm/unclassified, truncated attention payloads, and dribble-control writes.
