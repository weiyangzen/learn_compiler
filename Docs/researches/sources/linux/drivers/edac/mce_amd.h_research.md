# Research: sources/linux/drivers/edac/mce_amd.h

## Purpose
`mce_amd.h` is the shared interface header for AMD EDAC machine-check decoding. It provides compact field-extraction macros for MCA status/error codes, enumerations naming transaction/cache/address classes, the per-family decoder-ops structure, and the public registration hooks used by memory-controller-specific ECC decoders.

## Important APIs/data structures
- Bitfield macros:
- `EC(x)`, `LOW_SYNDROME(x)`, `HIGH_SYNDROME(x)` extract core error-code and syndrome pieces.
- `TLB_ERROR(x)`, `MEM_ERROR(x)`, `BUS_ERROR(x)`, `INT_ERROR(x)` classify major MCA categories.
- `TT(x)`, `II(x)`, `LL(x)`, `TO(x)`, `PP(x)`, `UU(x)`, `R4(x)` and companion `*_MSG()` macros interpret subfields.
- Enums `tt_ids`, `ll_ids`, `ii_ids`, and `rrrr_ids` provide symbolic names for transaction type, cache level, memory-vs-IO class, and memory transaction subtypes.
- `struct amd_decoder_ops`: the per-family callback table for MC0/MC1/MC2 decoding.
- Public functions:
- `amd_register_ecc_decoder(void (*f)(int, struct mce *))`
- `amd_unregister_ecc_decoder(void (*f)(int, struct mce *))`

## Control flow
This header contains no executable control flow, but it defines the contract followed by `mce_amd.c` and any AMD memory-controller EDAC module that wants deeper DRAM-ECC decoding. `mce_amd.c` uses the classification macros to steer per-bank decode paths and uses `struct amd_decoder_ops` to swap in family-specific MC0/MC1/MC2 interpreters at init time. A separate EDAC driver can register a callback with `amd_register_ecc_decoder()`, after which `mce_amd.c` will invoke it when a decoded MCE corresponds to a DRAM ECC condition.

## Dependencies
- Linux notifier infrastructure only indirectly through the broader EDAC/MCE subsystem.
- `asm/mce.h` for `struct mce`.
- String tables such as `tt_msgs`, `ii_msgs`, and `pp_msgs`, which are defined in `mce_amd.c`.

## Integration points
- Shared by `mce_amd.c` and any AMD memory-controller-specific ECC decoder module.
- Exposes the callback-registration API that lets a DRAM controller driver augment the generic MCA decoding with node/address-specific reporting.
- Provides the macro vocabulary used throughout AMD EDAC logging and classification.

## Risks
- Many macros directly index string tables through extracted bitfields; misuse outside the intended decode context can produce out-of-range or misleading labels.
- The header bakes in legacy MCA field interpretations, so changing bit semantics for new families requires coordination with the implementation in `mce_amd.c`.
- Because the callback API is just a function pointer registration, there is no multiplexing or arbitration if multiple consumers attempt to register.

## Test/build signals
- Build signals: this header is lightweight and architecture-specific; successful compilation mainly proves the MCE and EDAC headers remain compatible.
- Runtime signals come indirectly from `mce_amd.c`, which exercises the macros and callback declarations.
- Regression coverage should verify that clients can register/unregister the ECC decoder callback and that the extracted-field macros still match the intended MCA bit layout.
