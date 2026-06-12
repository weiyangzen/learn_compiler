# Research: sources/linux/include/linux/rmi.h

## Purpose
This header defines the Synaptics RMI4 bus-facing data structures, platform data, transport operations, driver callbacks, and device/driver state shared by RMI transport and function drivers.

## Important APIs/Data Structures
Important platform structures include `struct rmi_2d_axis_alignment`, `struct rmi_2d_sensor_platform_data`, `struct rmi_gpio_data`, `struct rmi_f01_power_management`, `struct rmi_device_platform_data_spi`, and `struct rmi_device_platform_data`. Bus structures include `struct rmi_function_descriptor`, `struct rmi_transport_dev`, `struct rmi_transport_ops`, `struct rmi_driver`, `struct rmi_device`, `struct rmi4_attn_data`, and `struct rmi_driver_data`. APIs include `rmi_register_transport_device()`, `rmi_unregister_transport_device()`, `rmi_set_attn_data()`, `rmi_driver_suspend()`, and `rmi_driver_resume()`.

## Control Flow
An I2C/SPI transport creates an `rmi_transport_dev`, supplies block read/write/reset operations, and registers it with the RMI core. The core discovers function descriptors, creates function containers, manages IRQ masks/status, and dispatches attention data through an internal FIFO. Driver callbacks handle reset, IRQ bit changes, product ID storage, and input-parameter setup.

## Dependencies
The header depends on device, interrupt, input, kfifo, list, module, kernel, and basic type headers. It references IRQ domains, mutexes, input devices, and RMI function containers supplied by the implementation.

## Integration Points
RMI I2C/SPI transport drivers, RMI function drivers such as F01/F11/F30/F34, and Linux input devices meet at this interface. Platform data customizes axis transforms, touchpad/touchscreen behavior, GPIO/button quirks, power management, and SPI timings.

## Risks
Platform data controls user-visible input coordinate transforms and firmware reporting masks, so incorrect values can break input behavior. IRQ mask state is shared and mutex-protected; transport drivers must not bypass core synchronization. The local snapshot contains a duplicated `sensor_pdata` field in `struct rmi_device_platform_data`, which is a source-copy build risk.

## Test/Build Signals
Build RMI core with I2C/SPI transports and representative function drivers. Runtime tests should cover device discovery, function descriptor parsing, attention FIFO handling, suspend/resume, reset recovery, coordinate transforms, and touchpad GPIO/button quirks.
