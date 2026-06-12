# Research: sources/linux/drivers/slimbus/stream.c

## Purpose
Implements the exported SLIMbus stream lifecycle used by audio clients: allocate, prepare, enable, disable, unprepare, and free stream runtime objects.

## Important APIs/data structures
Exports `slim_stream_allocate()`, `slim_stream_prepare()`, `slim_stream_enable()`, `slim_stream_disable()`, `slim_stream_unprepare()`, and `slim_stream_free()`. It uses `struct slim_stream_runtime`, `struct slim_port`, `struct slim_channel`, `struct slim_stream_config`, presence-rate and segment-distribution lookup tables, and SLIMbus transaction helpers.

## Control flow
Allocation creates a runtime and links it into the device stream list. Prepare allocates ports from the port mask, maps sample rate to presence-rate code, picks ISO versus PUSH/PULL protocol, assigns channel IDs, and connects each port. Enable either delegates to `ctrl->enable_stream` or sends a standard reconfiguration sequence to define, define-content, activate channels, and reconfigure now. Disable optionally calls `ctrl->disable_stream`, deactivates/removes channels, and reconfigures. Unprepare disconnects ports and frees the port array; free unlinks and releases the runtime.

## Dependencies
Depends on SLIMbus private definitions, public SLIMbus stream config, ALSA PCM direction constants, Linux allocation/list APIs, and controller `slim_do_transfer()` behavior.

## Integration points
ASoC-style clients map startup/hw_params/trigger/shutdown behavior onto these APIs. Hardware drivers can override generic channel programming with `enable_stream` and `disable_stream`, as Qualcomm NGD does.

## Risks
Several helper calls in loops ignore return values after state mutation, so partial failures can leave software state ahead of hardware state. Unsupported sample rates return `-EINVAL`. `rt->ports` leaks if prepare fails after allocation but before all operations finish.

## Test/build signals
Compile validates exported symbols for SLIMbus audio users. Runtime tests should exercise supported rates, playback/capture directions, multiple ports, controller-specific enable paths, generic enable paths, and cleanup after failed prepare/enable.
