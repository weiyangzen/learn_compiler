# Research: sources/linux/include/linux/soundwire/sdw.h

## Purpose
This is the main Linux SoundWire subsystem interface. It defines SoundWire bus, master, slave, port, stream, message, property, and callback contracts used by controller drivers, peripheral drivers, and audio stream management.

## Important APIs/data structures
Important constants define device numbers, frame dimensions, device/port limits, data directions, stream types, port data modes, clock-stop behavior, and quirks. Major structures include `sdw_slave_prop`, `sdw_master_prop`, `sdw_slave_id`, `sdw_slave`, `sdw_driver`, `sdw_bus_params`, `sdw_master_ops`, `sdw_master_port_ops`, `sdw_stream_runtime`, `sdw_bus`, `sdw_stream_config`, `sdw_port_config`, `sdw_port_params`, and `sdw_transport_params`. Public APIs cover property reads, bus registration, stream allocation/configuration/prepare/enable/disable/release, clock stop entry/exit, slave ID extraction, BPT transfers, and register read/write/update operations.

## Control flow
Master drivers fill `sdw_bus` with ops and properties, then call `sdw_bus_master_add()`. Slave drivers register an `sdw_driver`, match with `sdw_slave_id`, read properties, and receive callbacks for status, bus configuration, port preparation, interrupts, and clock stop. Stream setup allocates a `sdw_stream_runtime`, adds master and slave port configurations, computes bus parameters, then transitions through configured, prepared, enabled, disabled, deprepared, and released states. When `CONFIG_SOUNDWIRE` is disabled, slave stream and register access helpers warn once and return failure.

## Dependencies
The header depends on core device model types, completions, ID allocation, IRQ domains, mutexes, list handling, bitfield helpers, module device tables, and SDCA support.

## Integration points
It integrates ASoC/audio drivers, SoundWire controller drivers, firmware-described slave discovery, interrupt domains, debugfs, SDCA helper state, and BPT firmware/data transfer paths.

## Risks
The API has several state machines: enumeration, initialization, stream state, bank switching, and clock-stop sequencing. Misordered stream calls or incorrect port/bank parameters can break active audio. Disabled stubs compile but fail at runtime. Multi-link and lane-bandwidth fields require consistent controller implementation.

## Test/build signals
Build signals include `CONFIG_SOUNDWIRE` enabled and disabled coverage. Runtime signals include successful bus registration, slave enumeration, property parsing, stream state transitions, register IO, clock-stop resume, and interrupt callback delivery.
