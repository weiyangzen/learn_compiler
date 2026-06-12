# Research: sources/linux/drivers/cpufreq/speedstep-smi.c

## Purpose
This driver supports legacy Intel SpeedStep systems where the BIOS exposes an IST/SMI interface for reading and changing CPU speed. It is firmware-mediated rather than PCI-register or pure-MSR based.

## Important APIs/Data Structures
- Module parameters `smi_port`, `smi_cmd`, and `smi_sig` allow overriding BIOS-provided SMI transport settings.
- `speedstep_freqs[]` is a two-state frequency table.
- `speedstep_smi_ownership()` asks BIOS firmware for control of the SMI interface.
- `speedstep_smi_get_freqs()` attempts to read low/high frequencies directly from the BIOS.
- `speedstep_set_state()` emits the SMI command to switch state and retries up to `SMI_TRIES`.
- `speedstep_driver` includes `.resume` because SMI ownership may need reacquisition after suspend.

## Control Flow
- `speedstep_init()` validates the CPU, restricts support to specific PIII-era processors, reads BIOS IST data, resolves the SMI command/port/signature, and registers the CPUFreq driver.
- `speedstep_cpu_init()` only supports CPU0, acquires SMI ownership, tries the BIOS frequency query, and falls back to `speedstep_get_freqs()` from the shared library when direct BIOS reporting is unavailable.
- `speedstep_target()` calls `speedstep_set_state()` for the requested low/high index.
- `speedstep_resume()` reacquires ownership after resume.

## Dependencies
- CPUFreq core plus x86 CPU matching.
- BIOS-provided `ist_info` transport data from `<asm/ist.h>`.
- Shared SpeedStep helpers from `speedstep-lib.h`.

## Integration Points
- Registers as `speedstep-smi` and plugs into generic CPUFreq governors through a two-entry frequency table.
- Uses the shared library for CPU identification and as a fallback low/high probe path.
- Firmware ownership semantics make suspend/resume integration part of the driver contract.

## Risks
- The whole control path depends on BIOS SMI behavior, which is opaque and historically buggy.
- The file contains explicit workaround logic for systems where direct BIOS frequency queries hang or return nonsense.
- State switching disables preemption/interrupts around firmware calls, so retries and delays can be intrusive.

## Test/Build Signals
- Built as a module with `module_init()` / `module_exit()`.
- Success signals are non-zero low/high frequency detection and successful SMI ownership acquisition.
- Failures show up as missing IST signature/command information, unsupported CPU type, repeated unsuccessful state changes, or fallback probing that cannot detect two distinct speeds.
