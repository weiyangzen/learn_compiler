# Research: sources/linux/drivers/crypto/caam/key_gen.c

## Purpose
This file generates MDHA split keys using a CAAM job ring. It converts a normal HMAC key into the precomputed ipad/opad form expected by CAAM for accelerated authenticated operations.

## Important APIs/Data Structures
- `split_key_done()`: completion callback translating JR status into `struct split_key_result`.
- `gen_split_key()`: builds and submits the split-key descriptor, updates `struct alginfo`, and writes the derived key into the caller buffer.
- `struct split_key_result`: defined in `key_gen.h`, carries completion and error state.

## Control Flow
`gen_split_key()` derives the split-key output size from `alginfo.algtype`, validates it against `max_keylen`, allocates a descriptor, copies the input key into the output buffer, DMA-maps that buffer bidirectionally, and constructs a descriptor that loads the key into class-2, starts HMAC init, triggers zero-length FIFO input to force internal expansion, and FIFO-stores the resulting split key. It then enqueues the job through `caam_jr_enqueue()`, waits for completion, unmaps DMA, and returns either success or a translated hardware error.

## Dependencies
- JR transport from `jr.h`.
- Descriptor construction from `desc_constr.h`.
- Error translation from `error.h`.
- Type helpers and constants from `key_gen.h`.

## Integration Points
- Used by CAAM algorithm implementations that need precomputed HMAC split keys.
- Shares the generic `struct alginfo` contract with other descriptor builders.

## Risks
- Caller supplies both input and output buffers; misuse of `max_keylen` or output storage size can cause incorrect operation.
- The routine mutates `adata->keylen` and `adata->keylen_pad`, so callers must treat `alginfo` as in/out state.

## Test/Build Signals
- Exports both `split_key_done` and `gen_split_key`.
- Debug logging emits input, descriptor, and output dumps when enabled.
