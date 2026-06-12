# Research: sources/linux/arch/s390/kernel/cert_store.c

## Purpose
This file implements s390 certificate-store import via DIAG 0x320 and projects the discovered certificates into a kernel keyring plus a small sysfs control surface.

## Important APIs/data structures
Core data structures model the DIAG 320 payloads: `struct vcssb`, `struct vce_header`, `struct vcb_header`, `struct vcb`, and `struct vce`. Key exported integration points are indirect: the file registers `key_type_cert_store_key`, creates a `cert_store` keyring, and exposes sysfs attributes `cs_status` and `refresh`. Important internal functions are `diag320()`, `check_certificate_valid()`, `create_cs_keyring()`, `create_key_from_sevcb()`, `add_certificates_to_keyring()`, `fill_cs_keyring()`, and `cert_store_init()`.

## Control flow
Initialization in `cert_store_init()` creates debug facilities, sysfs state, and attempts to populate the certificate-store keyring. Population flows through `fill_cs_keyring()`: query DIAG 320 subcodes, fetch store metadata with `get_vcssb()`, create/clean the destination keyring, then iterate certificate indices and for each one fetch a single-entry VCB with `get_sevcb()`, extract a `vce`, validate its flags/format/hash, and instantiate a `cert_store_key` in the keyring. Refresh operations serialize through `cs_refresh_lock` and rebuild the keyring. Cleanup paths invalidate/unlink old keys and may re-register the custom key type if earlier cleanup had to unregister it.

## Dependencies
The file depends on the keyring subsystem, sysfs/kobject infrastructure, `crypto/sha2.h`, s390 debug logging, DIAG support, EBCDIC conversion, and SCLP environment data. It also uses vmalloc for DIAG buffers because returned blocks may be page-aligned and variable-sized.

## Integration points
It integrates with DIAG 0x320 firmware services, the kernel keyring API, `/proc/keys` display via the custom describe hook, debugfs-style s390 debug buffers, and sysfs controls under the certificate-store kobject.

## Risks
This code bridges firmware-provided binary blobs into kernel key objects, so validation is crucial. Risks include token mismatch retries, variable buffer sizing, malformed certificate metadata, and keyring cleanup ordering. The file also relies on specific EBCDIC-to-ASCII handling for descriptions and on DIAG return-code semantics that are platform-specific.

## Test/build signals
There are no dedicated tests here. Build confidence comes from successful linkage with `CONFIG_CERT_STORE`. Runtime signals include successful keyring population, sensible `cs_status` values, valid certificate hashes, and usable debug output when DIAG requests fail.
