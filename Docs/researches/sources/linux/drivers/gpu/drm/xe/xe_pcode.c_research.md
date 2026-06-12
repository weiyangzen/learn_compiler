# Research: sources/linux/drivers/gpu/drm/xe/xe_pcode.c

## Purpose
`xe_pcode.c` centralizes access to Xe PCODE firmware mailboxes. It provides serialized read/write/request helpers, PCODE readiness polling, and minimum frequency table initialization.

## Important APIs/Data Structures
- `xe_pcode_write_timeout()`, `xe_pcode_write64_timeout()`, and `xe_pcode_read()` perform basic mailbox transactions.
- `xe_pcode_request()` repeatedly sends a request until the reply matches an expected mask/value, with a preemption-disabled retry path.
- `xe_pcode_init_min_freq_table()` writes the GT/ring minimum frequency table.
- `xe_pcode_ready()` waits for dGPU PCODE init completion through the root tile.
- `xe_pcode_init()` initializes the tile PCODE mutex.
- `xe_pcode_probe_early()` checks early readiness.
- `pcode_mailbox_status()` decodes PCODE error bits into Linux errno values.

## Control Flow
Mailbox access checks `skip_pcode`, ensures the mailbox is not busy, writes data registers, writes `PCODE_READY | mbox`, waits for the ready bit to clear, optionally reads reply data, then decodes status. Public helpers take `tile->pcode.lock` except early/unlocked paths. Request polling first tries a short preemptible loop, then logs and retries with preemption disabled for a longer window. PCODE readiness is skipped for non-dGPU and `skip_pcode` devices, otherwise it polls the root tile for up to three minutes.

## Dependencies
The file depends on PCODE register/command definitions from `xe_pcode_api.h`, Xe MMIO helpers, tile/device helpers, mutexes, delays, DRM managed initialization, and Linux error injection support.

## Integration Points
- Probe calls early PCODE readiness through `xe_pci.c`/device early init paths.
- PM resume paths call `xe_pcode_ready(xe, true)` after D3cold/system resume.
- GuC power/frequency code and other feature code can issue PCODE reads/writes through this API.
- Frequency table initialization feeds power and latency behavior on LLC platforms.

## Risks
- Mailbox transactions are serialized by a tile mutex; unlocked early access must only happen before concurrency exists.
- PCODE timeout handling can add long probe/resume latency on dGPU failures.
- The request function returns `status ? status : ret`, so PCODE status errors take precedence over polling timeout.
- `skip_pcode` causes helpers to return success without hardware interaction, which must only be set for platforms where that is valid.

## Test/Build Signals
- `ALLOW_ERROR_INJECTION()` marks early probe for fault-injection testing.
- Build coverage verifies register definitions and API signatures.
- Probe/resume logs expose PCODE timeout or mailbox error decoding.
- Frequency/power-management tests are the meaningful runtime signal.
