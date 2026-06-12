# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_cfg_strings.h

## Purpose
This header centralizes section names, key names, service tokens, and formatted config-key templates used across the QAT config and control paths.

## Important APIs/Data Structures
Important data is the set of `ADF_*` string macros, especially `ADF_GENERAL_SEC`, `ADF_SERVICES_ENABLED`, `ADF_CFG_*` service tokens, and the formatted ETR/coalescing key templates.

## Control Flow
There is no runtime flow here; the value of this file is consistency. Producers and consumers of the config database all rely on the exact same literals.

## Dependencies
It depends on no project-local runtime code and is consumed broadly by config, parsing, admin, and control code.

## Integration Points
It is the naming contract for the config database and one small part of the userspace control ABI.

## Risks
The main risk is accidental renaming or partial updates. String drift causes “key not found” or “invalid service string” failures that can look unrelated to this header.

## Test/Build Signals
Signals are successful inclusion and later correct lookup/parsing behavior. There are no tests in the header.
