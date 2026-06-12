# Research: sources/linux/drivers/devfreq/hisi_uncore_freq.c

## Purpose
`hisi_uncore_freq.c` is an ACPI/PCC-based devfreq driver for HiSilicon uncore frequency domains. It communicates with platform firmware over a PCC mailbox to enumerate supported frequencies, query/set the current operating mode and rate, optionally install a platform-controlled pseudo governor, and publish CPU-affinity metadata for the managed uncore domain.

## Important APIs/data structures
- PCC transport structures:
  - `struct hisi_uncore_pcc_data`
  - `struct hisi_uncore_pcc_shmem`
- `struct hisi_uncore_freq`: driver state with PCC channel, lock, devfreq handle, related CPU mask, capability flags.
- PCC command enum includes:
  - `HUCF_PCC_CMD_GET_CAP`
  - `HUCF_PCC_CMD_GET_FREQ`
  - `HUCF_PCC_CMD_SET_FREQ`
  - `HUCF_PCC_CMD_GET_MODE` / `SET_MODE`
  - `HUCF_PCC_CMD_GET_PLAT_FREQ_NUM` / `GET_PLAT_FREQ_BY_IDX`
- Key helpers:
  - `hisi_uncore_init_pcc_chan()`
  - `hisi_uncore_cmd_send()`
  - `hisi_uncore_init_opp()`
  - `hisi_uncore_devfreq_register()`
- Custom governor: `hisi_platform_governor`

## Control flow
- Probe allocates state, discovers the PCC subspace ID from ACPI `_CRS`, initializes the PCC channel, then queries firmware for supported frequencies and creates dynamic OPP entries for them.
- It reads platform capability bits, conditionally registers a global pseudo governor if platform-controlled mode is supported, derives the `related_cpus` mask from `related-package` or `related-cluster` firmware properties, and finally registers the devfreq device.
- `hisi_uncore_cmd_send()` serializes all mailbox transactions:
  - enforces PCC minimum request turnaround time
  - writes a command plus payload into shared memory
  - rings the mailbox
  - polls for completion/error bits
  - copies return data back to the caller
- Target changes are implemented by mapping the requested devfreq OPP to MHz and sending `HUCF_PCC_CMD_SET_FREQ`.
- Initial governor selection depends on firmware mode:
  - `HUCF_MODE_PLATFORM` uses `hisi_platform`
  - otherwise the device starts under `performance`

## Dependencies
- ACPI PCC mailbox infrastructure, devfreq core, PM OPP, topology helpers, cpumask utilities, sysfs attribute groups, mailbox framework.

## Integration points
- Firmware is the real control plane: frequency tables, modes, and current rate all come from PCC commands.
- Devfreq sysfs gets an extra `related_cpus` read-only attribute group.
- The file contributes a shared pseudo governor whose registration is reference-counted across devices.

## Risks
- Firmware/API correctness is critical. Most core operations fail if PCC commands time out or return errors.
- Dynamic OPP construction uses a placeholder voltage of 1 V, which is acceptable only because the platform API appears frequency-driven rather than regulator-driven.
- The pseudo governor registry is global state; its reference counting must remain balanced across multiple devices and detach paths.

## Test/build signals
- ACPI match `HISI04F1` is the expected probe trigger.
- Runtime signals include successful PCC channel acquisition, populated dynamic OPPs, a readable `related_cpus` sysfs attribute, and either `hisi_platform` or `performance` as the initial governor depending on firmware mode.
