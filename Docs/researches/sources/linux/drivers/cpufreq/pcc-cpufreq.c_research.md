# Research: sources/linux/drivers/cpufreq/pcc-cpufreq.c

## Purpose
`pcc-cpufreq.c` implements the ACPI Processor Clocking Control (PCC) firmware interface. It uses a shared memory region and a doorbell register to ask platform firmware for current frequency information or to request a new performance level.

## Important APIs/data structures
- `struct pcc_header` mirrors the shared PCC control header, including command/status, nominal/minimum frequencies, and timing metadata.
- `struct pcc_cpu` stores per-CPU input/output buffer offsets inside the shared memory region.
- Global state includes the mapped PCC shared memory (`pcch_virt_addr`/`pcch_hdr`), the ACPI doorbell address, and bitmasks `doorbell_preserve`/`doorbell_write`.
- Core helpers are `pcc_cmd()`, `pcc_get_freq()`, `pcc_cpufreq_target()`, `pcc_get_offset()`, and `pcc_cpufreq_evaluate()`.

## Control flow
- `pcc_cpufreq_init()` late-registers a platform driver.
- `pcc_cpufreq_probe()` evaluates the PCC ACPI objects, maps the shared memory region, negotiates optional `_OSC`, allocates per-CPU offset storage, fills offsets via per-CPU `PCCP` evaluation, and registers the cpufreq driver.
- `pcc_cpufreq_cpu_init()` sets policy min/max directly from `pcch_hdr` frequency fields.
- `pcc_get_freq()` writes a `CMD_GET_FREQ` request into the CPU's shared input buffer, rings the doorbell with `pcc_cmd()`, reads the output buffer, and converts the returned percentage into kHz using the nominal frequency.
- `pcc_cpufreq_target()` wraps a `CMD_SET_FREQ` request in `cpufreq_freq_transition_begin/end()` and encodes the requested frequency as a percentage of nominal.
- `pcc_cpufreq_remove()` unregisters the driver and unmaps the shared memory.

## Dependencies
- ACPI object evaluation (`PCCH`, `PCCP`, optional `_OSC`), generic address-space reads/writes, MMIO mapping, per-CPU storage, and cpufreq core.

## Integration points
- Binds through a platform driver but its real hardware contract is firmware/ACPI, not device tree or SoC registers.
- Uses cpufreq's policy interface with direct min/max limits from firmware-advertised values.

## Risks
- The driver depends on firmware completing commands by setting `CMD_COMPLETE`; polling failures return errors or zero frequencies.
- Shared memory and doorbell access are globally serialized by `pcc_lock`, so latency or firmware hangs affect all CPUs.
- ACPI package parsing is strict and brittle; malformed objects cause probe failure.

## Test/build signals
- Strong runtime diagnostics exist through `pr_debug` dumps of PCC header fields, offsets, and command results.
- Probe success requires successful ACPI evaluation, mapping, and per-CPU offset extraction; each is a meaningful validation checkpoint.
- `POLL_LOOPS` and transition completion behavior are important timing-related test targets.
