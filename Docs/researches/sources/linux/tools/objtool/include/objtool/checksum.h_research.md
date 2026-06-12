# Research: sources/linux/tools/objtool/include/objtool/checksum.h

## Purpose
Provides inline checksum helpers for livepatch-aware objtool builds, allowing function bodies to be hashed while instructions are processed.

## Important APIs/Data Structures
- `checksum_init(struct symbol *func)` creates and resets an XXH3 state on a function symbol.
- `checksum_update(struct symbol *func, struct instruction *insn, const void *data, size_t size)` feeds instruction/data bytes into the state and emits optional debug checksum output.
- `checksum_finish(struct symbol *func)` stores the final digest in `func->csum.checksum` and clears the state pointer.
- In non-`BUILD_KLP` builds, all helpers compile to no-ops.

## Control Flow
Callers initialize a function checksum before scanning relevant bytes, update it for each instruction or data fragment, then finish once the function has been fully processed. The compiled behavior is selected entirely by `BUILD_KLP`.

## Dependencies
Includes `objtool/elf.h` for `struct symbol` and checksum storage. The livepatch path depends on XXH3 state APIs declared through `checksum_types.h`; debug output depends on `dbg_checksum()` from warning infrastructure.

## Integration Points
The checksum is consumed by livepatch diff generation to identify changed functions between original and patched objects. The no-op branch lets common objtool code call checksum helpers without requiring livepatch dependencies.

## Risks
`checksum_update()` assumes `func->csum.state` is valid; callers must call `checksum_init()` before updates. `checksum_finish()` clears the state pointer without freeing it here, so ownership is implicit in the XXH lifecycle expected by the wider implementation.

## Test/Build Signals
`BUILD_KLP` builds must link with xxhash support and produce `.discard.sym_checksum` data for `klp-diff`. Non-KLP builds should compile without pulling in xxhash and should show no checksum side effects.
