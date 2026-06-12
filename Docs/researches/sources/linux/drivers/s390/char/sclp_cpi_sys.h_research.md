# Research: sources/linux/drivers/s390/char/sclp_cpi_sys.h

## Purpose
Declares the kernel-facing Control Program Identification setter.

## Important APIs/Data Structures
Exports one prototype: `sclp_cpi_set_data(const char *system, const char *sysplex, const char *type, u64 level)`. The function validates and sends CPI identity data through SCLP in the implementation file.

## Control Flow
The header defines no internal flow. Callers pass three short identity strings and a level value; the implementation performs validation, stores normalized values, and issues the SCLP request.

## Dependencies
Requires `u64` to be available through including context; in practice callers include Linux or SCLP type headers before this header.

## Integration Points
Used by kernel code that wants to set SCLP CPI data without going through sysfs.

## Risks
The minimal header does not include `<linux/types.h>`, so include ordering matters if used standalone. Callers must handle negative errno from the implementation.

## Test/Build Signals
Build signal is successful declaration visibility and type resolution. Runtime signal is the implementation's SCLP response when called.
