# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_leds.c

## Purpose
`igc_leds.c` integrates igc hardware LEDs with the Linux LED class and the `netdev` hardware-control trigger. It exposes three device LEDs and maps brightness or netdev trigger modes to the `IGC_LEDCTL` register.

## Important APIs/Data Structures
The exported functions are `igc_led_setup(struct igc_adapter *adapter)` and `igc_led_free(struct igc_adapter *adapter)`. The local `struct igc_led_classdev` binds a `struct led_classdev` to a netdev and LED index.

Static helpers select per-LED mode/blink masks, write/read `IGC_LEDCTL`, implement brightness setting, validate supported netdev trigger flags, set/get hardware-control mode, report the associated device, generate LED names, and register individual LED class devices.

## Control Flow
`igc_led_setup()` initializes `adapter->led_mutex`, allocates three LED class-device wrappers, registers each LED, stores the array on success, and unwinds registered LEDs on failure. `igc_led_free()` unregisters all three and frees the allocation.

For user changes, brightness maps directly to ON/OFF modes with blinking disabled. Hardware control accepts one link speed mode or combined RX+TX activity; single-direction activity and mixed unsupported modes are rejected. Register writes are wrapped in runtime PM get/put and `adapter->led_mutex`.

## Dependencies
The file includes Linux bits, LED, netdevice, runtime PM, and userspace LED headers, plus `igc.h`. It depends on `adapter->pdev`, `adapter->netdev`, `adapter->led_mutex`, `adapter->leds`, `rd32`, `wr32`, `IGC_LEDCTL`, `kzalloc_objs`, `led_classdev_register`, and `led_classdev_unregister`.

## Integration Points
This file connects the PCI/netdev adapter to the Linux LED subsystem. It shares hardware access serialization through the adapter mutex and runtime PM. LED naming uses PCI domain and device ID, while hardware control binds the LEDs to the associated netdev device.

## Risks
LED register fields are packed in one register, so incorrect masks or missing locking can corrupt another LED's mode. `igc_led_hw_control_get()` only sets flags for recognized hardware modes; callers may receive zero for ON/OFF or unknown modes. Runtime PM errors from `pm_runtime_get_sync()` are not checked, so a suspended or failing device could still be accessed.

## Test/Build Signals
Build signals are LED subsystem callback signature compatibility and availability of adapter fields. Runtime signals include LED class devices appearing under sysfs, brightness toggles changing physical LEDs, netdev trigger offload accepting supported flags, unsupported flag combinations returning `-EOPNOTSUPP`, and clean unregister on device removal.
