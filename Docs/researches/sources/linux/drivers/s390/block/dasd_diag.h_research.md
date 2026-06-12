# Research: sources/linux/drivers/s390/block/dasd_diag.h

## Purpose

This header defines the command constants, interrupt subcodes, flags, scalar block types, and packed parameter-list structures used by the DASD DIAG discipline. It is the ABI description shared by the DIAG discipline implementation and the z/VM DIAG 0x250/0x210 interfaces.

## Important APIs/Data Structures

- Request type constants: `MDSK_WRITE_REQ` and `MDSK_READ_REQ`.
- DIAG 0x250 function codes: `INIT_BIO`, `RW_BIO`, and `TERM_BIO`.
- Device class constants: `DEV_CLASS_FBA` and `DEV_CLASS_ECKD`.
- External interrupt subcodes: `DASD_DIAG_CODE_31BIT` and `DASD_DIAG_CODE_64BIT`.
- I/O flags: `DASD_DIAG_RWFLAG_ASYNC`, `DASD_DIAG_RWFLAG_NOCACHE`, and `DASD_DIAG_FLAGA_FORMAT_64BIT`.
- `struct dasd_diag_characteristics`: packed DIAG 0x210 response-style device characteristics.
- `blocknum_t` and `sblocknum_t`: 64-bit unsigned/signed block-number types.
- `struct dasd_diag_bio`: one DIAG block I/O descriptor containing request type, status, block number, and data buffer.
- `struct dasd_diag_init_io`: parameter list for initializing/terminating a block I/O environment.
- `struct dasd_diag_rw_io`: parameter list for read/write block I/O, including interrupt parameter and bio-list pointer.

## Control Flow

This header has no executable control flow. Its definitions drive control flow in `dasd_diag.c`: initialization uses `dasd_diag_init_io` with `INIT_BIO`, termination uses the same structure with `TERM_BIO`, and normal reads/writes use `dasd_diag_rw_io` plus an array of `dasd_diag_bio` descriptors with `RW_BIO`.

The interrupt subcode constants allow the external interrupt handler to determine whether the interrupt parameter arrived in the 31-bit or 64-bit field. The default flag macro selects 64-bit DIAG parameter-list format.

## Dependencies

- Kernel fixed-width integer types such as `u8`, `u16`, `u32`, `u64`, and `s64`.
- `dasd_diag.c` depends on these definitions to match the hypervisor ABI exactly.
- Pointer fields in the packed structures assume the target s390 kernel ABI used by the DIAG discipline.

## Integration Points

- Included by `dasd_diag.c` for all DIAG discipline parameter-list construction.
- The structures are passed directly to `diag210()` and DIAG 0x250 calls, so their packing and alignment are part of the runtime interface with z/VM.
- `DASD_DIAG_FLAGA_DEFAULT` centralizes the selected DIAG format and is assigned in initialization and read/write I/O parameter blocks.

## Risks

- Any field reordering, size change, alignment change, or packing removal can break DIAG calls.
- `struct dasd_diag_bio` contains a native pointer while the surrounding layout is packed/aligned; cross-mode assumptions must match the s390 DIAG ABI.
- The status fields are written by the DIAG environment, so callers must treat these structures as both input and output.
- Constants are terse and hardware-interface-specific; using a read/write function code or request type in the wrong parameter list would fail at runtime rather than compile time.

## Test/Build Signals

- Compile-time coverage comes from building `dasd_diag.c`, which instantiates and passes each structure to DIAG helpers.
- ABI-sensitive checks should verify structure sizes, packing, and alignment against the z/VM DIAG specification used by this driver.
- Runtime signals include successful DIAG initialization, correct asynchronous interrupt parameter decoding, and valid read/write completion status in bio descriptors.
