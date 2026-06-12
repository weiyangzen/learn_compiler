# Research: sources/linux/drivers/mmc/core/sdio_cis.c

## Purpose
`sdio_cis.c` reads and parses SDIO Card Information Structure tuples for the common card area and individual SDIO functions. It extracts vendor/device IDs, revision strings, common transfer parameters, and per-function block/enable-timeout data while preserving unknown tuples for function drivers.

## Important APIs/data structures
Public APIs are `sdio_read_common_cis()`, `sdio_free_common_cis()`, `sdio_read_func_cis()`, and `sdio_free_func_cis()`. Internal parsers include `cistpl_vers_1()`, `cistpl_manfid()`, `cistpl_funce_common()`, `cistpl_funce_func()`, and `sdio_read_cis()`. `struct cis_tpl` maps tuple codes/subtuple codes to parsers, and `struct sdio_func_tuple` stores queued raw tuples.

## Control flow
`sdio_read_cis()` reads the three-byte CIS pointer from CCCR/FBR space, walks tuple code/link/data entries until end markers, parses known tuples, queues unknown or unparsed tuples, and links common tuples into function tuple lists. Function CIS parsing fills missing vendor/device IDs from the card common CIS when absent.

## Dependencies
The file depends on `mmc_io_rw_direct()` from `sdio_ops.h`, SDIO register definitions, MMC card/function structures, jiffies/time helpers, and heap allocation. It uses rate-limited logging for unknown tuples.

## Integration points
`sdio.c` reads common and function CIS data during card/function initialization. `sdio_bus.c` frees function CIS data on device release. Client drivers can inspect queued raw tuples such as GPS/UART subtuples.

## Risks
Malformed CIS data can produce invalid tuple lengths, unexpected loops, or parse failures. The code has timeout logic but the timeout is scoped inside the tuple loop, so it mainly limits repeated unknown tuple warnings/processing in that local iteration. The listed source contains an extra `};` after `cis_tpl_funce_list`, which is a build-risk signal. Memory ownership is subtle because function tuple lists may point into common card tuples.

## Test/build signals
Build `sdio_cis.o` and run SDIO enumeration on cards with standard and vendor-specific tuples. Verify sysfs info/vendor/device fields and driver-visible tuple lists. Negative tests should include short/invalid tuples and missing function vendor/device IDs.
