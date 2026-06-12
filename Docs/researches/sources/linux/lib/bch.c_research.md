# Research: sources/linux/lib/bch.c

## Purpose
`bch.c` implements a runtime-configurable binary BCH encoder/decoder for error-correcting codes. It computes ECC parity, decodes received data/ECC, and reports bit error locations without modifying the data itself.

## Important APIs and Data Structures
- Public APIs: `bch_init()`, `bch_encode()`, `bch_decode()`, and `bch_free()`.
- Main state: `struct bch_control`, including Galois field tables, modulo tables, syndrome buffers, ECC buffers, polynomial caches, `m`, `t`, `n`, `ecc_bits`, and `ecc_bytes`.
- Internal polynomial structures: `struct gf_poly` and `struct gf_poly_deg1`.
- Key algorithms: Galois field arithmetic, Berlekamp-Massey error locator generation, Berlekamp Trace / BTZ root finding, optional Chien search reference path, and generator-polynomial construction.

## Control Flow
`bch_init()` validates parameters, selects or accepts a primitive polynomial, allocates all tables/buffers, builds Galois field tables, computes the generator polynomial, builds mod-8 encoding tables, and builds the degree-2 root-solving base.

`bch_encode()` loads any existing ECC, processes unaligned bytes, processes aligned 32-bit words with precomputed modulo tables, handles trailing bytes, and stores ECC bytes back if requested.

`bch_decode()` either uses provided syndromes or computes them from data and received/calculated ECC, derives an error locator polynomial, finds its roots, translates raw locations into data/ECC bit positions, and returns the number of errors or a negative error.

## Dependencies
The file depends on `linux/bch.h`, allocation helpers, bit operations, `bitrev8()`, endian helpers, and module/export support. `CONFIG_BCH_CONST_PARAMS` can replace runtime parameters with compile-time constants for optimization.

## Integration Points
NAND, MTD, storage, and hardware ECC drivers can use this generic implementation or pass hardware-produced syndromes into `bch_decode()` to skip earlier decode stages. Callers interpret returned `errloc` entries and apply data correction themselves.

## Risks
- Parameter bounds are strict: supported `m` is limited to 5-15 unless the implementation is extended.
- Stack and heap use grow with `m*t`; high correction strengths need careful memory review.
- `bch_decode()` accepts several mutually dependent input combinations; invalid combinations return `-EINVAL`.
- The listed source contains duplicated lines in `gf_div()`, `gf_poly_mod()`, and `build_mod8_tables()` that appear to be syntax/build blockers if present literally.
- Incorrect `swap_bits` settings produce valid-looking but wrong error locations.

## Test/Build Signals
- Build with dynamic parameters and with `CONFIG_BCH_CONST_PARAMS`.
- Round-trip tests should inject 0 through `t` bit errors into data and ECC, verify reported locations, and confirm more than `t` errors return `-EBADMSG`.
- Hardware-integration tests should cover the syndrome-only decode path.
- Compile checks should specifically catch the apparent duplicate-line syntax defects in this subset.
