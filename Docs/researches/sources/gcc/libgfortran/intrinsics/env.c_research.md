# Research: sources/gcc/libgfortran/intrinsics/env.c

## Purpose
This file implements the legacy `GETENV` intrinsic and the standard `GET_ENVIRONMENT_VARIABLE` intrinsic.

## Important APIs/Data Structures
The exports are `PREFIX(getenv)`, `get_environment_variable_i4`, and `get_environment_variable_i8`. The standard routine uses status codes `GFC_SUCCESS`, `GFC_VALUE_TOO_SHORT`, `GFC_NAME_DOES_NOT_EXIST`, `GFC_NOT_SUPPORTED`, and `GFC_FAILURE`.

## Control Flow
`GETENV` validates both arguments, blank-fills the destination, trims the variable name with `fc_strdup`, calls `getenv`, and copies any returned value into the Fortran buffer. `GET_ENVIRONMENT_VARIABLE` adds optional outputs for value length, status, and trim behavior: it can either trim or preserve trailing blanks in the name, reports missing variables distinctly, and returns the full logical value length even when the caller buffer is too short.

## Dependencies
It depends on `libgfortran.h`, `<string.h>`, C `getenv`, and helper string conversion routines `fc_strdup`, `fc_strdup_notrim`, and `cf_strcpy`.

## Integration Points
This file is the runtime boundary between Fortran fixed-length strings and the C process environment. Front-end lowering depends on the specific optional-argument and status-code behavior in the F2003 routine.

## Risks
Environment variable names with trailing blanks can behave differently depending on `trim_name`, which is correct but subtle. The old and new intrinsics also differ in error signaling: `GETENV` raises runtime errors for missing required arguments or zero-length strings, while the standard intrinsic prefers status reporting.

## Test/Build Signals
Tests should cover present and absent variables, truncation reporting, `trim_name=.false.`, blank-padded names, and consistency between 4-byte and 8-byte status/length wrappers.
