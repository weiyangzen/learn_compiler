# Research: sources/gcc/libgfortran/intrinsics/getlog.c

## Purpose
This file implements the g77 `GETLOG` intrinsic, returning the login name associated with the current effective user.

## Important APIs/Data Structures
The exported routine is `PREFIX(getlog)(char *login, gfc_charlen_type login_len)`. It can source the name via `getpwuid_r`, `getpwuid`, `getlogin`, or a MinGW `GetUserName` shim.

## Control Flow
The function blank-fills the output buffer, then chooses the best available host API via preprocessor branches. The preferred path is `getpwuid_r(geteuid())`, which avoids the fragility of `getlogin`; older or less capable targets fall back to `getpwuid` or `getlogin`. If a name is obtained, it is truncated as needed and copied into the Fortran string.

## Dependencies
It depends on `libgfortran.h`, `<string.h>`, optional `<unistd.h>`, `<pwd.h>`, and Windows user-name APIs on MinGW.

## Integration Points
This is a portability-heavy compatibility intrinsic. It normalizes several host user-identity mechanisms into one fixed-length Fortran string interface.

## Risks
Login-name semantics vary widely across platforms and session types, so results are not guaranteed to match shell expectations. The fallback order is deliberate and should be preserved because `getlogin` is less reliable than querying the effective UID.

## Test/Build Signals
Tests should cover normal retrieval, truncation, MinGW fallback behavior, and environments where `getlogin` is unavailable but passwd lookups work.
