# Research: sources/linux/include/linux/sed-opal-key.h

## Purpose
This header abstracts read/write access to SED Opal authentication keys, allowing a platform keystore to provide the actual storage implementation.

## Important APIs/Data Structures
The public APIs are `sed_read_key(char *keyname, char *key, u_int *keylen)` and `sed_write_key(char *keyname, char *key, u_int keylen)`. With `CONFIG_PSERIES_PLPKS_SED`, they are external declarations; otherwise inline stubs return `-EOPNOTSUPP`.

## Control Flow
SED Opal code requests a key by name through `sed_read_key()` or persists a key through `sed_write_key()`. On supported pseries PLPKS builds, those calls dispatch to platform keystore code. Unsupported builds fail explicitly with operation-not-supported.

## Dependencies
The header includes `linux/kernel.h` and is gated by `CONFIG_PSERIES_PLPKS_SED`.

## Integration Points
It integrates block SED Opal support with platform-provided protected key storage, especially the pseries PLPKS backend.

## Risks
Key buffers and lengths are raw pointers, so callers must provide valid storage and handle failures without leaking sensitive data. Unsupported configurations return `-EOPNOTSUPP`, which must not be interpreted as an empty key.

## Test/Build Signals
Build signals include pseries PLPKS SED configurations and default stub configurations. Runtime signals include successful key retrieval/write, correct key length handling, and failure paths when no supported keystore exists.
