# Research: sources/linux/include/linux/soundwire/sdw_intel.h

## Purpose
This header defines Intel-specific SoundWire register offsets, SHIM/ALH bitfields, platform contexts, DSP callback data, power-management quirks, and hardware operation callbacks.

## Important APIs/data structures
It defines cAVS/ACE SHIM and ALH register bases and bit masks, ACE2+ SHIM2 vendor registers, wake and sync controls, stream capability fields, and ALH stream config fields. Data structures include `sdw_intel_stream_params_data`, `sdw_intel_stream_free_data`, `sdw_intel_ops`, `sdw_intel_acpi_info`, `sdw_intel_ctx`, `sdw_intel_res`, and `sdw_intel_hw_ops`. Public functions include `sdw_intel_acpi_scan()`, `sdw_intel_probe()`, `sdw_intel_startup()`, `sdw_intel_exit()`, `sdw_intel_process_wakeen_event()`, and `sdw_intel_thread()`.

## Control flow
Intel initialization is explicitly split: ACPI scan detects links, probe allocates devices/context, startup performs hardware configuration, and the DSP driver controls final interrupt enablement. Stream callbacks communicate params/free/trigger events to the audio driver. Hardware-specific callbacks in `sdw_intel_hw_ops` implement link power, bus start/stop, wake, bank switch, synchronization, DAI registration, and BPT operations.

## Dependencies
It depends on ACPI, IRQ return types, SoundWire core definitions, device/DAI/PCM forward declarations through included headers, mutexes, list handling, and HDaudio bus integration.

## Integration points
It bridges Intel DSP/HDAudio drivers, SoundWire bus links, ACPI firmware data, ALH stream programming, multi-link synchronization, debugfs, and power-management wake flows.

## Risks
SHIM register access is shared and protected by locks; incorrect read-modify-write sequencing can affect multiple links. Clock-stop quirks have strong wake/re-enumeration consequences. Link masks may be firmware-reported but further restricted by machine-specific DSP policy.

## Test/build signals
Build signals include Intel SoundWire drivers and hardware ops variants compiling. Runtime signals include ACPI link count/mask detection, link startup, threaded IRQ handling, wake event processing, and successful stream parameter callbacks.
