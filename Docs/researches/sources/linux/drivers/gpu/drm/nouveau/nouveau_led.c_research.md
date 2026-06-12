# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_led.c

## Purpose
`nouveau_led.c` registers and controls the NVIDIA logo LED through the Linux LED class when the board exposes a logo LED PWM GPIO.

## Important APIs/Data Structures
It implements `nouveau_led_init()`, `nouveau_led_suspend()`, `nouveau_led_resume()`, and `nouveau_led_fini()`. LED callbacks read/write brightness through `nouveau_led_get_brightness()` and `nouveau_led_set_brightness()`.

## Control Flow
Init finds a `DCB_GPIO_LOGO_LED_PWM` GPIO via NVKM GPIO, allocates `struct nouveau_led`, sets name/max/callbacks, and registers the LED class device. Brightness reads compute duty/divider from PDISPLAY SOR PWM registers; writes program a 100 Hz PWM divider and duty cycle. Suspend/resume delegate to LED core if registered, and fini unregisters/frees the object.

## Dependencies
The file depends on Linux LED class support, NVKM GPIO lookup, NVIF MMIO reads/writes through the client device object, and `nouveau_drm` state.

## Integration Points
Core driver lifecycle calls these hooks. Userspace interacts via the LED class interface, while the hardware effect is direct register programming of PDISPLAY SOR PWM.

## Risks
The implementation directly pokes fixed display PWM registers based on assumptions documented in comments. It only checks for GPIO presence, not broader display ownership conflicts. Register access while the GPU is suspended could be unsafe if lifecycle ordering changes.

## Test/Build Signals
Runtime signals include a registered `nvidia-logo` LED, brightness reads matching programmed duty/divider, suspend/resume not warning, and no LED registration on boards without the matching GPIO.
