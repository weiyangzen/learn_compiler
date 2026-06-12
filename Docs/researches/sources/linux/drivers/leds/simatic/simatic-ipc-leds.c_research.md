# Research: sources/linux/drivers/leds/simatic/simatic-ipc-leds.c

## Purpose
This legacy SIMATIC IPC LED driver exposes status LEDs controlled through a two-byte I/O port at `0x404E` as Linux LED class devices.

## Important APIs/Data Structures
`struct simatic_ipc_led` stores the I/O-bit mask, LED name, and `struct led_classdev`. `simatic_ipc_leds_io` defines six status LEDs. `simatic_ipc_led_set_io()` and `simatic_ipc_led_get_io()` implement LED class brightness callbacks, protected by `reg_lock`.

## Control Flow
Probe reads SIMATIC platform data and supports only `SIMATIC_IPC_DEVICE_227D` and `SIMATIC_IPC_DEVICE_427E`. For 227D, it byte-swaps all LED masks. It requests the I/O region and registers each LED class device with max brightness `LED_ON`. Brightness writes read the current word from the port and clear the LED bit to turn on or set it to turn off, reflecting active-low hardware.

## Dependencies
The file depends on SIMATIC IPC platform data, port I/O access (`inw`/`outw`), managed I/O region reservation, LED class APIs, platform-driver binding, and spinlock protection around register read-modify-write.

## Integration Points
It binds to a SIMATIC platform device named by `KBUILD_MODNAME`, receives model information from the SIMATIC IPC base platform layer, and creates LED class devices named by color and `LED_FUNCTION_STATUS`.

## Risks
The global `simatic_ipc_leds_io` array is mutated for 227D byte order during probe, so multiple devices with different byte order would conflict. Active-low bit semantics can be easy to invert. The getter reads the port without taking `reg_lock`, so concurrent read/write ordering is not serialized.

## Test/Build Signals
Build requires `CONFIG_LEDS_SIEMENS_SIMATIC_IPC`. Runtime signals include successful reservation of I/O port `0x404E` size 2, six LED class registrations on supported models, and correct on/off behavior through LED sysfs brightness.
