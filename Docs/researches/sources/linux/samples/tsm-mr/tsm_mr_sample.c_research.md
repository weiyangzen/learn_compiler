# Research: sources/linux/samples/tsm-mr/tsm_mr_sample.c

## Purpose
Expose emulated Trusted Security Module measurement registers through the TSM MR framework.

## Important APIs/Data Structures
Defines `sample_report` with static/config/runtime MRs and a report digest. Uses `struct tsm_measurement_register`, `TSM_MR_`, flags `TSM_MR_F_NOHASH`, `TSM_MR_F_LIVE`, `TSM_MR_F_RTMR`, `struct tsm_measurements`, and a miscdevice.

## Control Flow
Refresh computes a SHA-512 digest over the report fields. Write extends supported MRs by hashing old value plus supplied data according to the MR hash algorithm. Module init creates a TSM MR attribute group and registers a miscdevice; exit deregisters and frees the group.

## Dependencies
Depends on TSM MR APIs, miscdevice, and SHA-2 crypto helpers.

## Integration Points
Integrates TSM MR sysfs-style attributes with a miscdevice container.

## Risks
This is emulated data with hard-coded initial values and should not be interpreted as real platform measurements.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_TSM_MR`; runtime success is miscdevice registration and exposed MR attributes.
