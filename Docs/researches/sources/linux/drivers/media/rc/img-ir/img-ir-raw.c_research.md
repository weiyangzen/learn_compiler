# Research: sources/linux/drivers/media/rc/img-ir/img-ir-raw.c

## Purpose
This file implements the ImgTec raw IR receiver path. Instead of using the hardware decoder, it reports signal edges to rc-core's software raw decoders.

## Important APIs/Data Structures
Public entry points are `img_ir_probe_raw()`, `img_ir_remove_raw()`, `img_ir_setup_raw()`, and `img_ir_isr_raw()`. Important state lives in `struct img_ir_priv_raw`: the raw `rc_dev`, echo timer, and last input level. `ECHO_TIMEOUT_MS` controls when a final idle sample is synthesized.

## Control Flow
Probe allocates an `RC_DRIVER_IR_RAW` device, assigns `RC_MAP_EMPTY`, and registers it. Setup enables rise/fall edge interrupts. The ISR calls `img_ir_refresh_raw()`, which reads `IMG_IR_STATUS`, filters duplicate double-edge noise, stores the edge with `ir_raw_event_store_edge()`, and runs `ir_raw_event_handle()`. The echo timer emits a final sample after edge silence so software decoders can observe the final space. Remove unregisters rc-core, disables edge IRQs, clears pending edge status, frees the device, and deletes the timer.

## Dependencies
It depends on `img-ir.h` register definitions, the parent driver's shared spinlock, Linux timers, and rc-core raw-event helpers.

## Integration Points
The parent ImgTec driver dispatches IRQ status to this file when raw support is active. Software decoders such as NEC, RC5, or Sony then consume the raw events through rc-core.

## Risks
Duplicate rise/fall interrupts and final-space handling are subtle; too much filtering can drop real short pulses, while too little can inject noise. Remove must coordinate `raw->rdev` and timer deletion to avoid use after unregister.

## Test/Build Signals
Build depends on `CONFIG_IR_IMG_RAW`. Runtime signals include raw rc-device registration, edge interrupts enabled in `IMG_IR_IRQ_ENABLE`, successful software decode of raw protocols, and no timer callbacks after removal.
