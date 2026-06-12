# Research: sources/linux/drivers/media/rc/rc-core-priv.h

## Purpose
This private rc-core header defines the internal raw IR event interfaces shared by rc-core, raw protocol decoders/encoders, LIRC support, and optional BPF LIRC hooks. It is the contract between `rc-main.c`, `rc-ir-raw.c`, and individual raw decoder modules.

## Important APIs/data structures
`struct ir_raw_handler` describes a raw protocol handler: protocol mask, decode and encode callbacks, carrier, minimum timeout, and optional raw register/unregister hooks. `struct ir_raw_event_ctrl` is per-`rc_dev` raw state: client list node, decoder thread, KFIFO of `struct ir_raw_event`, edge timer state, previous/current events, and per-protocol decoder state blocks conditionally compiled for enabled decoders.

The header declares `rc_open`, `rc_close`, raw event lifecycle functions, raw handler registration functions, and LIRC/BPF integration hooks. It also defines encoder timing structures for Manchester, pulse-distance, and pulse-length modulation.

## Control flow
The header does not run code directly, but its inline helpers are used throughout decoder and encoder control flow. `geq_margin`, `eq_margin`, `is_transition`, `decrease_duration`, and `is_timing_event` standardize decoder state-machine checks. `ir_raw_gen_pulse_space` appends paired pulse/space events and updates the caller's remaining buffer count.

## Dependencies
It depends on `media/rc-core.h`, Linux slab allocation, UAPI BPF definitions, KFIFO declarations through included rc-core context, and optional configuration symbols such as `CONFIG_LIRC`, `CONFIG_BPF_LIRC_MODE2`, and many `CONFIG_IR_*_DECODER` switches.

## Integration points
This file is the internal integration surface for raw IR protocol modules. Decoder modules register `struct ir_raw_handler`; rc-core allocates `struct ir_raw_event_ctrl`; LIRC receives both raw events and scancode events through the declared hooks. Optional BPF support attaches program arrays to raw event control state.

## Risks
Because decoder state for many protocols lives in one per-device struct, configuration changes alter structure size and layout. The shared `ir_raw_handler_lock` is central to raw event processing and handler changes, so lock ordering and blocking behavior matter. Inline timing helpers assume unsigned durations and simple margins, which can hide overflow or malformed timing data if callers do not clamp inputs.

## Test/build signals
Build signals vary with configuration: LIRC and BPF stubs compile away when disabled, while decoder state blocks appear only when their decoders are enabled. Testing should include raw RX registration, decoder module registration/unregistration, protocol switching, LIRC disabled builds, LIRC enabled builds, and BPF LIRC builds.
