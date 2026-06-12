# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman_keygen.c

## Purpose
This file implements the FMan KeyGen block setup used for RX hashing and frame-queue distribution. It initializes KeyGen hardware, clears port bindings, manages a small in-memory scheme table, writes indirect scheme registers, and binds a hardware port to a generated hashing scheme.

## Important APIs/Data Structures
Public APIs are `keygen_init()` and `keygen_port_hashing_init()`. Internal register layouts are `struct fman_kg_regs`, `struct fman_kg_scheme_regs`, and `struct fman_kg_pe_regs`. `struct keygen_scheme` stores one scheme's hardware port, base FQID, hash range, hash shift, match vector, and hashing mode. `struct fman_keygen` owns the 32 scheme slots and KeyGen register base.

## Control Flow
`keygen_init()` allocates `struct fman_keygen`, writes global defaults and error enables, clears default override registers, iterates over all 64 hardware ports to clear scheme and classification-plan bindings, enables scheme interrupts, and sets the global KeyGen enable bit. `keygen_port_hashing_init()` validates FQID and hash-size constraints, finds a free scheme, initializes it for hard-coded IPv4/L4 hashing, writes the scheme registers through `keygen_scheme_setup()`, and binds the scheme to the target hardware port through `keygen_bind_port_to_schemes()`.

## Dependencies
The implementation depends on big-endian MMIO accessors, kernel allocation helpers, and Linux integer types. It is initialized from `fman.c` after the FMan core maps the KG register block. Consumers are expected to pass hardware port IDs and queue IDs from the FMan/DPAA port setup path.

## Integration Points
`fman_init()` calls `keygen_init()` and stores the handle in `struct fman`. RX port setup can then call `keygen_port_hashing_init()` through the exported symbol to create distribution schemes. The schemes enqueue to BMI through the default NIA and distribute over a contiguous FQID range.

## Risks
The action-register wait loop busy-waits until the GO bit clears and has no timeout, so faulty hardware can hang the caller. Scheme allocation is first-fit and has no explicit release path in this file. Only hard-coded extraction fields are supported, so extending hashing requires careful register programming. `hash_base_fqid` alignment to `hash_size` is documented in comments but not enforced.

## Test/Build Signals
Build signals include exported symbol resolution and register-structure compatibility with FMan core code. Runtime signals include successful KeyGen enablement, absence of action-register errors, successful scheme binding, and packet distribution across the configured power-of-two FQID range.
