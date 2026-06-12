# Research: sources/linux/drivers/gpu/drm/radeon/smu7_discrete.h

## Purpose

`smu7_discrete.h` defines the packed SMU7 firmware table ABI for discrete GPUs. It extends the common SMU7 definitions with voltage, graphics, memory, PCIe link, UVD, external-clock, fan, memory-controller, and fuse table layouts used to describe a full discrete-GPU DPM policy to SMU firmware.

## Important APIs/Data Structures

- `SMU7_SoftRegisters` contains runtime firmware soft registers for timers, feature enables, display PHY config, DPM enabled-level masks, logging buffers, ULV thresholds, and handshake timing.
- `SMU7_Discrete_VoltageLevel`, `SMU7_Discrete_GraphicsLevel`, `SMU7_Discrete_MemoryLevel`, `SMU7_Discrete_LinkLevel`, `SMU7_Discrete_UvdLevel`, and `SMU7_Discrete_ExtClkLevel` describe per-domain DPM levels.
- `SMU7_Discrete_ACPILevel` and `SMU7_Discrete_Ulv` describe low-power ACPI and ultra-low-voltage entries.
- `SMU7_Discrete_DpmTable` is the main firmware DPM table, combining PID controllers, system flags, voltage tables, graphics/memory/link/media levels, boot levels, intervals, thermal limits, PPM/TDP fields, BAPM thermal arrays, boot voltages, and low-SCLK interrupt thresholds.
- `SMU7_Discrete_MCArbDramTimingTable`, `SMU7_Discrete_MCRegisters`, and related address/set structures carry memory timing and register programming data.
- `SMU7_Discrete_FanTable` and `SMU7_Discrete_PmFuses` carry fan curve and fuse-derived leakage/current-limit data.

## Control Flow

The header has no executable flow. DPM code is expected to collect VBIOS/platform data, populate the packed tables, upload them to firmware offsets described by `smu7.h`, and let SMU firmware perform runtime transitions across graphics, memory, link, and media levels. Memory timing tables are indexed by SCLK and MCLK levels for firmware-controlled clock changes.

## Dependencies

The file includes `smu7.h` for shared limits and `SMU7_PIDController`. It depends on SMU count constants used through `SMU7_MAX_LEVELS_*` and uses packed layout to match firmware. Consumers must provide endian conversion and SMU SRAM copy/message logic.

## Integration Points

- Discrete SMU7 DPM table builders populate `SMU7_Discrete_DpmTable` from BIOS power tables, dependency tables, memory timings, fan policy, and fuse data.
- Firmware table upload paths use `SMU7_Discrete_MCRegisters`, fan, DPM, and fuse records at offsets discovered through `SMU7_Firmware_Header`.
- Runtime clock and voltage switching depends on per-level fields such as dividers, spread-spectrum values, display watermarks, throttle enables, voltage minimums, and boot indices.
- Thermal, fan, BAPM, PPM, and TDP policy code shares the fan/fuse/power fields in this header.

## Risks

- Packed discrete firmware layouts are fragile; adding padding or changing field width breaks SMU consumption.
- The file contains a suspicious duplicate `MvddVoltage` member in `SMU7_Discrete_StateInfo`; consumers must match the existing ABI rather than infer semantic uniqueness.
- Table counts are bounded by constants, so callers must clamp BIOS-provided levels before populating arrays.
- Multi-byte fields require the byte order expected by firmware; the header does not enforce conversion.

## Test/Build Signals

- Compile coverage validates the table field names used by discrete SMU7 DPM code.
- Runtime signals include successful DPM table upload, memory clock transitions, PCIe link changes, UVD/VCE/ACP/SAMU level changes, fan behavior, and thermal throttling.
- SMU table rejection, bad memory timing, fan miscalibration, or incorrect voltage/fuse behavior point to population or ABI mismatches in these structures.
