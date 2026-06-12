# Research: sources/linux/arch/powerpc/platforms/pseries/plpks_sed_ops.c

## Purpose
This file provides PLPKS-backed key storage for self-encrypting drive (SED) OPAL keys on POWER LPAR systems. It packages SED authority/range metadata with a small fixed key payload and reads or writes that object through PLPKS.

## Important APIs/Data Structures
- `struct plpks_sed_object_data`: on-media PLPKS object format containing version, authority, range, key length, and up to 32 key bytes.
- `plpks_init_var()`: lazily probes PLPKS availability once and initializes a `struct plpks_var` for the SED component namespace.
- `sed_read_key()` and `sed_write_key()`: exported read/write entry points used by the SED/OPAL layer.

## Control Flow
The first call into either read or write runs `plpks_init_var()`, which caches whether PLPKS is available. Reads populate a local `plpks_sed_object_data`, call `plpks_read_os_var()`, clamp the returned key length, and copy the key to the caller. Writes fill the object header, remove any existing key object with `plpks_remove_var()`, and then call `plpks_write_var()` to store the new object.

## Dependencies
It depends on PLPKS object storage helpers, the public SED OPAL key interface, and fixed constants that define the PLPKS component and mangled label used for the boot PIN.

## Integration Points
The integration point is the generic SED/OPAL key management layer, which can call `sed_read_key()` and `sed_write_key()` without needing to understand PLPKS. This file also consumes the PLPKS availability and object APIs exported by `plpks.c`.

## Risks
The object format is fixed and limited to 32 bytes of key material, so callers must stay within that contract. The code silently ignores failures from the pre-write remove step because missing objects are acceptable; that also means stale-object cleanup issues are harder to diagnose. It caches PLPKS availability permanently after first use, which is fine for boot-time feature state but not for hypothetical dynamic changes.

## Test/Build Signals
There is no initcall; build/use signals are link-time integration with the SED subsystem and runtime `pr_err()` only when PLPKS is initially unavailable. Validation is an end-to-end OPAL key read/write flow on a system with PLPKS enabled.
