# Research: sources/linux/drivers/crypto/caam/desc_constr.h

## Purpose
This header provides the inline descriptor-construction toolkit layered on top of the raw constants in `desc.h`. It is the main software abstraction for building job/shared descriptors safely and compactly.

## Important APIs/Data Structures
- Descriptor sizing helpers: `desc_len()`, `desc_bytes()`, `desc_end()`, `pad_sg_nents()`.
- Initialization helpers: `init_desc()`, `init_sh_desc()`, `init_sh_desc_pdb()`, `init_job_desc()`, `init_job_desc_pdb()`, `init_job_desc_shared()`.
- Append helpers for pointers, inline data, commands, jumps, moves, loads/stores, FIFO operations, sequence pointers, and math commands.
- `struct alginfo`: compact algorithm/key description reused by key-loading and protocol-descriptor builders.
- `desc_inline_query()`: calculates which items fit inline under the 64-word CAAM descriptor limit.
- `append_proto_dkp()`: special helper for derived-key protocol descriptors.

## Control Flow
There is no standalone runtime entrypoint; callers construct descriptors incrementally by initializing a header, then appending commands and pointers. Each helper updates the descriptor word count in the header, handles endianness/pointer width, and applies command-specific quirks such as external lengths, inline immediates, or pointer omission for special load/store destinations.

## Dependencies
- Raw command encodings from `desc.h`.
- Register/endianness helpers from `regs.h`.
- Global CAAM runtime properties exported from `error.c`: `caam_ptr_sz` and `caam_little_end`.

## Integration Points
- Used directly by controller RNG instantiation, JR-based RNG/PRNG, key generation, PKC descriptor creation, QI descriptor handling, and other CAAM algorithm files outside this subset.
- Serves as the canonical abstraction for all software-authored CAAM descriptors.

## Risks
- Everything is inline, so misuse is not centrally validated at runtime.
- Descriptor size accounting depends on correct pointer-width configuration; a bad `caam_ptr_sz` would corrupt every builder.
- Some helpers intentionally reserve descriptor space without writing bytes yet, which is subtle for readers and easy to misuse.

## Test/Build Signals
- No direct tests in this file.
- Successful descriptor consumers across the driver act as integration coverage.
- Debug builds can emit append positions and descriptor dumps from caller sites.
