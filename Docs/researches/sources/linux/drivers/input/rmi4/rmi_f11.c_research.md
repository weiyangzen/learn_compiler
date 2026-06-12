# Research: sources/linux/drivers/input/rmi4/rmi_f11.c

## Purpose
Implements Synaptics RMI4 Function 11, the legacy 2-D touch sensor function. It discovers F11 query/control layouts, configures a shared RMI input device, and reports multitouch or relative pointer data through common 2-D sensor helpers.

## Important APIs/Data Structures
`struct f11_data` combines parsed query flags, control registers, packet buffers, IRQ masks, platform data, and an embedded `struct rmi_2d_sensor`. `struct f11_2d_sensor_queries`, `struct f11_2d_ctrl`, and `struct f11_2d_data` describe F11 capabilities, writable controls, and packet offsets. Key functions include `rmi_f11_get_query_parameters()`, `f11_2d_construct_data()`, `rmi_f11_finger_handler()`, `rmi_f11_config()`, and `rmi_f11_resume()`.

## Control Flow
Probe calls `rmi_f11_initialize()`, which reads feature-query bits, parses sensor query registers, reads control registers, applies device-tree or platform sensor policy, reads max X/Y controls, builds packet offsets, allocates tracking/object arrays, writes adjusted controls, and stores function data. Probe then calls `rmi_2d_sensor_configure_input()`. Config sets or clears absolute and relative IRQ masks and writes controls. Attention reads packet data from transport attention data or directly from data registers, processes finger state and absolute/relative objects, assigns MT slots when kernel tracking is enabled, reports events, and syncs the MT frame. Resume optionally delays and sends a rezero command.

## Dependencies
Depends on the RMI core, input core, multitouch slot APIs, and `rmi_2d_sensor` helpers for axis alignment, object processing, and input device configuration. Device tree parsing is delegated to `rmi_2d_sensor_of_probe()` when an OF node is present.

## Integration Points
The handler `rmi_f11_handler` binds function `0x11`. It consumes `rmi_device_platform_data.sensor_pdata`, shares the RMI driver's input device, and cooperates with transport prefetch via `drvdata->attn_data`. It uses two IRQ masks derived from `fn->irq_pos` for absolute and relative reports.

## Risks
F11 packets are computed from a large set of optional query fields; an offset mistake can corrupt event decoding or desynchronize shared attention data. The source snapshot contains suspicious duplicated `else` text in initialization and writes control registers in config using `fn->fd.query_base_addr` rather than the control base, both worth compile/runtime scrutiny. Truncated attention data is processed as partial complete fingers, which avoids overread but can drop contacts.

## Test/Build Signals
Build signals include the exported `rmi_f11_handler` for function `0x11` and use of input-mt APIs. Runtime validation should cover probe on devices with and without optional queries, absolute and relative IRQ masking, MT slot assignment, suspend/resume rezero, and event correctness under both direct register reads and transport attention payloads.
