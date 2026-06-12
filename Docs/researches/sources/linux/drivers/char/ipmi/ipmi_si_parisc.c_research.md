# Research: sources/linux/drivers/char/ipmi/ipmi_si_parisc.c

## Purpose
Registers IPMI SI support for PA-RISC hardware and converts a discovered `parisc_device` into a minimal `si_sm_io` description for the common SI core.

## Important APIs/data structures
- `ipmi_parisc_probe()`: fills `struct si_sm_io` with KCS defaults, memory address space, no IRQ, and the device HPA base before calling `ipmi_si_add_smi()`.
- `ipmi_parisc_remove()`: removes the SI instance by backing device.
- `ipmi_parisc_driver` and `ipmi_parisc_tbl`: PA-RISC match and bus registration objects.

## Control flow
- Module init path calls `register_parisc_driver()` through `ipmi_si_parisc_init()`.
- Probe always assumes a KCS-style interface with byte-wide registers and no interrupt setup.
- Remove path delegates cleanup to `ipmi_si_remove_by_dev()`.
- Shutdown unregisters only if init previously succeeded.

## Dependencies
- PA-RISC bus headers and registration APIs.
- Shared SI types and helpers from `ipmi_si.h`.

## Integration points
- Feeds the generic SI core rather than implementing protocol logic locally.
- Device lifetime is owned by the PA-RISC driver core.

## Risks
- The file hard-codes KCS and no-IRQ assumptions; unusual PA-RISC firmware would not be represented here.
- There is little local validation beyond the bus match and `ipmi_si_add_smi()` result.

## Test/build signals
- Build signal is the static PA-RISC device table plus exported init/shutdown entry points.
- Runtime signal is a debug log of the discovered base address and success/failure of `ipmi_si_add_smi()`.
