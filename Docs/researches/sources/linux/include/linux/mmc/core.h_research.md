# Research: sources/linux/include/linux/mmc/core.h

## Purpose
This header defines the core MMC request model: commands, data payloads, request grouping, UHS-II native command storage, and synchronous helper entry points.

## Important APIs/data structures
- `struct uhs2_command` stores UHS-II packet header, argument, payload, packet length, half-duplex mode, and response bytes.
- `struct mmc_command` stores opcode, argument, response words, response/command flags, retry and error state, busy timeout, associated data/request pointers, optional UHS-II command, and SDUC extended address state.
- `struct mmc_data` stores data timeout, block size/count/address, transfer direction and CQE flags, transferred byte count, scatterlist, mapped segment count, and host cookie.
- `struct mmc_request` groups optional SET_BLOCK_COUNT, main command, data, stop command, completions, done and recovery callbacks, host pointer, tag, crypto context, and embedded UHS-II command.
- Flag macros define native and SPI response types (`MMC_RSP_R1`, `MMC_RSP_R1B`, `MMC_RSP_R2`, etc.), command classes (`MMC_CMD_AC`, `MMC_CMD_ADTC`, etc.), and data direction/queue flags.
- Exposed helpers include `mmc_wait_for_req()`, `mmc_wait_for_cmd()`, `mmc_hw_reset()`, `mmc_sw_reset()`, and `mmc_set_data_timeout()`.

## Control flow
Upper layers assemble a `struct mmc_request` with command, optional data, optional stop, and callbacks, then submit it through host operations. The host fills response and error fields and completes request completions or calls `done`. Synchronous helper APIs submit and wait. CQE paths use request tags, data queue flags, recovery callbacks, and host CQE hooks.

## Dependencies
The header depends on completions and base types. It forward-declares `mmc_host`, `mmc_card`, `mmc_data`, and `mmc_request` to keep the core request contract independent of host/card internals.

## Integration points
`host.h` consumes these request structures in `mmc_host_ops` and `mmc_cqe_ops`. Command-number headers (`mmc.h`, `sd.h`, `sdio.h`) provide opcodes and status bits used inside `mmc_command`. Block, SDIO, tuning, reset, and UHS-II code all exchange requests through this contract.

## Risks
Response flag combinations must match the command protocol; wrong flags cause bad CRC/opcode validation or missing busy waits. Data direction and scatterlist metadata must match the DMA mapping path. Completion and callback ownership must be consistent to avoid double completion, lost recovery, or use-after-free. UHS-II response length and payload bounds are fixed by this header.

## Test/build signals
Build with regular MMC, SPI MMC, CQE, UHS-II, and crypto configs. Runtime signals include single and multi-block reads/writes, busy commands, timeout/CRC error injection, command retries, CQE recovery, SDUC extended addressing, and hardware/software reset paths.
