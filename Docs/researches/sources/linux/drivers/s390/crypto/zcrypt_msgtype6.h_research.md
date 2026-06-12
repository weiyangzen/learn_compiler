# Research: sources/linux/drivers/s390/crypto/zcrypt_msgtype6.h

## Purpose
This header defines message type 6 and reply type 86 wire structures plus the public preparation, speed-index, and lifecycle functions for CEXxC/CEXxP zcrypt operations.

## Important APIs/Data Structures
`struct type6_hdr` models the AP request header. `struct type86_hdr` and `struct type86_fmt2_ext` model type 86/87 replies. Constants define message type name, variants (`DEFAULT`, `NORNG`, and `EP11`), reply codes, format code, and speed buckets `LOW`, `MEDIUM`, and `HIGH`. Prototypes expose `prep_cca_ap_msg()`, `prep_ep11_ap_msg()`, `prep_rng_ap_msg()`, `speed_idx_cca()`, `speed_idx_ep11()`, `zcrypt_msgtype6_init()`, and `zcrypt_msgtype6_exit()`.

## Control Flow
The header itself has no executable functions. It defines the layout that the implementation fills before queueing and parses after replies return. Preparation functions are designed to initialize an already allocated `ap_message` and return function code/domain metadata to callers.

## Dependencies
It includes `asm/zcrypt.h` for `ica_xcRB`, `ep11_urb`, and AP/zcrypt ABI structures.

## Integration Points
Message type 6 implementation, error conversion, CCA helper code, EP11 helper code, and CEX queue setup all depend on these definitions. The name and variant constants are used for operation-table lookup.

## Risks
The packed wire structures must match firmware-visible AP layouts. Field-size or offset changes can break all type 6 message exchange. Callers must provide sufficiently sized AP message buffers before invoking preparation functions.

## Test/Build Signals
Compile checks structure availability across zcrypt modules. Runtime signals include successful CCA/EP11 CPRB submission, RSA operations, and RNG operation through the registered type 6 variants.
