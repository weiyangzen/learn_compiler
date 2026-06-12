# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_cfg.h

## Purpose
This header declares the per-device configuration database API and the linked-list structures that hold sections and key/value pairs.

## Important APIs/Data Structures
Important data structures are `adf_cfg_key_val`, `adf_cfg_section`, and `adf_cfg_device_data`. The important APIs are config-store allocation, section/key insertion, deletion helpers, parameter lookup, and debugfs add/remove functions.

## Control Flow
There is no runtime control flow in the header. The paired source implements the database, while family drivers, service parsers, and the ioctl control path consume the API.

## Dependencies
It depends on common config constants, config strings, debugfs declarations, and the core device structure.

## Integration Points
It is the public in-kernel API boundary for configuration state used across startup and userspace-driven reconfiguration.

## Risks
The main risk is the absence of schema enforcement: the header exposes flexible string-based storage, so consistency depends on callers sharing exact section/key names and value meaning.

## Test/Build Signals
Signals are successful compilation of the config store and its callers. There are no tests in the header.
