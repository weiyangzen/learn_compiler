# Research: sources/linux/drivers/crypto/nx/nx.h

## Purpose
Defines the core shared data structures, constants, algorithm declarations, and helper prototypes for the NX encryption driver family.

## Important APIs/Data Structures
- `struct nx_sg`: NX scatterlist element format expected by pHyp.
- `struct nx_of`: cached OF-derived hardware limits and per-function/per-mode algorithm properties.
- `struct nx_stats`: shared operation/error counters.
- `struct nx_crypto_driver`: top-level driver-global state including VIO driver, stats, OF cache, and debugfs root.
- `struct nx_crypto_ctx`: per-transform hardware context with aligned CPBs, scatterlist pages, per-algorithm properties, statistics pointer, and private mode-specific storage.
- Mode-specific private structs: `nx_gcm_priv`, `nx_ccm_priv`, `nx_xcbc_priv`, `nx_ctr_priv`.
- Public prototypes for context init/exit and scatterlist/hcall helpers.

## Control Flow
- Algorithm files include this header to obtain the shared context shape and exported helper prototypes.
- `nx.c` fills `nx_driver.of`, `nx_driver.stats`, and per-context `props`.
- AEAD/shash/skcipher init callbacks declared here are implemented centrally and called by per-algorithm registration descriptors.

## Dependencies
- Power VIO types, Linux crypto internal types, and CTR definitions.
- Mode constants `NX_MAX_FC`, `NX_MAX_MODE` come from `nx_csbcpb.h`.

## Integration Points
- Shared by every NX encryption source file plus `nx_debugfs.c`.
- Extern declarations tie together algorithm objects compiled from separate translation units and registered centrally in `nx.c`.

## Risks
- `struct nx_crypto_ctx` layout is security-sensitive because it holds key material and hypervisor-facing pages; changes affect all algorithms.
- OF property indexing into `ap[NX_MAX_FC][NX_MAX_MODE][3]` assumes stable mode/function enumerations shared with `nx_csbcpb.h`.

## Test/Build Signals
- Header-only; build signal is successful compilation and linking of all NX encryption objects.
- Debugfs behavior is compile-time gated here by the `CONFIG_DEBUG_FS` macro wrappers.
