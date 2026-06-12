# Research: sources/linux/security/integrity/ima/ima_init.c

## Purpose
This file initializes IMA runtime state, including TPM discovery, crypto/template setup, restored measurement lists, boot aggregate insertion, policy/securityfs setup, key queueing, and initial kernel metadata measurement.

## Important APIs/data structures
- `boot_aggregate_name` names the first measurement entry.
- Global `ima_tpm_chip` stores the default TPM chip pointer.
- `ima_add_boot_aggregate()` creates the first measurement-list entry.
- Optional `ima_load_x509()` loads IMA and EVM X.509 certificates while temporarily disabling appraisal policy flags.
- `ima_init()` orchestrates core IMA initialization.

## Control flow
Initialization finds the TPM, initializes the IMA keyring, crypto transforms, templates, restores any kexec measurement buffer, initializes digests, adds boot aggregate, initializes policy, creates securityfs files, initializes key queueing and reboot notifier, and measures kernel version critical data. Boot aggregate uses a temporary iint and digest buffer, calculates TPM aggregate when a chip exists, then stores the template in the configured measurement PCR.

## Dependencies
The file depends on TPM APIs, integrity keyrings, IMA crypto/template/queue/policy/securityfs functions, kexec restore hooks, EVM X.509 loading, and generated kernel release string.

## Integration points
`ima_main.c` calls `ima_init()` from its late init path. `integrity_load_keys()` may call `ima_load_x509()` after rootfs readiness. The first measurement entry produced here anchors the runtime measurement list.

## Risks
Failure at any initialization stage aborts IMA setup. No TPM activates TPM-bypass behavior but still creates measurements. Loading IMA X.509 temporarily masks appraisal flags to avoid appraising the cert load itself.

## Test/build signals
Runtime signals include "No TPM chip found" when applicable, successful securityfs creation, first `boot_aggregate` measurement, restored kexec entries when present, and a `kernel_version` critical-data measurement.
