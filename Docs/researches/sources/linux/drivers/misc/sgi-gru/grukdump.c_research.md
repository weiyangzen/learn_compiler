# Research: sources/linux/drivers/misc/sgi-gru/grukdump.c

## Purpose
Implements ioctl support for dumping GRU chiplet state, including TFM/TGH handles and per-context CCH, CBR, TFH, CBE, and optional data-segment contents.

## Important APIs/Data Structures
Primary exported function is `gru_dump_chiplet_request()`. Helpers include `gru_user_copy_handle()`, `gru_dump_tfm()`, `gru_dump_tgh()`, `gru_dump_context()`, and `gru_dump_context_data()`. It uses dump request/header structures, GRU handle types, and `struct gru_state`.

## Control Flow
The dump request is copied from userspace and validated by GID. The code copies all TFM and TGH handles first, then iterates requested or all CCH contexts. Context dumping tries to lock the CCH handle, copies CCH state, derives allocated CBR/DSR counts, optionally flushes CBRs, copies related handles/data, unlocks, fills a header, and returns the number of contexts dumped.

## Dependencies
Depends on uaccess, nospec array-index hardening, GRU handle address helpers, CCH lock helpers, GRU state tables, and cache flush helpers.

## Integration Points
Dispatched by `gru_file_unlocked_ioctl()` for `GRU_DUMP_CHIPLET_STATE`. It complements proc/debug paths by providing a userspace buffer dump of hardware state.

## Risks
Buffer sizing is user-controlled and must be checked at each section; failures return `-EFBIG` or `-EFAULT`. Dumping while hardware is active can race with changing handle state, so best-effort CCH locking and optional flushes are used.

## Test/Build Signals
Runtime tests should request valid and invalid GIDs, too-small buffers, single-context and all-context dumps, data-inclusive dumps, and lock/flush options on active and inactive contexts.
