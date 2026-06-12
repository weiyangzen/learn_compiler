# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman_keygen.h

## Purpose
This header declares the public KeyGen interface used by the FMan core and RX port hashing setup. It intentionally exposes only an opaque KeyGen handle and two setup functions.

## Important APIs/Data Structures
The header forward-declares `struct fman_keygen` and `struct fman_kg_regs`. `keygen_init()` creates a KeyGen handle from a mapped register block. `keygen_port_hashing_init()` configures a hardware port for hash-based FQID distribution using a base queue ID and distribution size.

## Control Flow
The header has no executable control flow. Its intended sequence is that `fman.c` initializes the KeyGen once with `keygen_init()`, then later port code requests a per-port hashing scheme with `keygen_port_hashing_init()`.

## Dependencies
It includes `<linux/io.h>` because the initializer takes an `__iomem` register pointer. It relies on standard Linux integer types for hardware port and FQID arguments.

## Integration Points
The FMan core includes this header to initialize and retain `struct fman_keygen`. RX port code includes it or reaches it through FMan-owned state to enable queue spreading for a hardware port. The opaque handle prevents consumers from depending on the scheme-table layout in `fman_keygen.c`.

## Risks
The API exposes no teardown or scheme-release function, so lifetime is tied to the FMan core instance. The hashing initializer has a compact signature and cannot express custom extraction fields, symmetric hashing changes, or base-FQID alignment guarantees.

## Test/Build Signals
Build signals are correct `__iomem` typing and exported-symbol availability. Runtime signals come from the implementation: KeyGen init succeeds, hashing init rejects invalid FQID/range values, and RX traffic is spread over the requested queue range.
