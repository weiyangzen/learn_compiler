# Research: sources/linux/drivers/media/rc/gpio-ir-recv.c

## Purpose
This file implements a device-tree platform driver for simple GPIO-based IR receivers. It converts GPIO edge interrupts into raw IR edge events for rc-core decoders.

## Important APIs/Data Structures
`struct gpio_rc_dev` stores the `rc_dev`, GPIO descriptor, IRQ number, optional runtime-PM device pointer, and CPU latency QoS request. `gpio_ir_recv_irq` is the edge ISR. Probe allocates an `RC_DRIVER_IR_RAW` device and configures wake and optional autosuspend behavior.

## Control Flow
Probe requires an OF node, obtains an input GPIO and IRQ, allocates/configures the rc device, selects the keymap from `linux,rc-map-name` or `RC_MAP_EMPTY`, registers with rc-core, optionally enables runtime PM autosuspend from `linux,autosuspend-period`, and requests both-edge IRQs. The ISR optionally runtime-resumes the device, samples the GPIO value, stores an edge with `ir_raw_event_store_edge`, and schedules autosuspend. PM callbacks enable IRQ wake or disable the IRQ during system suspend and manage a zero-latency CPU QoS request during runtime resume.

## Dependencies
It depends on platform device/OF, gpiod, interrupts, runtime PM, CPU latency QoS, IRQ wake APIs, and rc-core raw IR support.

## Integration Points
The OF compatible string is `gpio-ir-receiver`. rc-core performs protocol decoding from the edge stream and maps keys via the configured keymap.

## Risks
Edge timing is sensitive to interrupt latency; the runtime PM/QoS path exists to reduce first-frame decode failures but only when configured. Incorrect GPIO polarity or missing both-edge IRQ support will corrupt pulse/space interpretation. `cpu_latency_qos_remove_request` is called in remove/runtime suspend only after autosuspend setup, so lifetime assumptions around `qos` matter.

## Test/Build Signals
Build under `CONFIG_IR_GPIO_CIR`. Runtime tests should validate OF probing, GPIO edge capture, rc-core decoding with configured keymap, wakeup-source behavior, autosuspend-period operation, and suspend/resume IRQ enablement.
