# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-pko-defs.h

## Purpose
This header defines the CSR and memory-table layout for the Packet Output engine. It covers queue topology, per-port and per-queue QoS masks, command-buffer configuration, CRC generation, rate limiting, debug/error reporting, engine occupancy, loopback settings, and statistics access.

## Important APIs/data structures
- `CVMX_PKO_MEM_*` macros name indirect memory tables for queue, iqueue, iport, and port mappings, plus throttle and debug tables.
- `CVMX_PKO_REG_*` macros expose direct control/status registers such as `FLAGS`, `CMD_BUF`, `CRC_*`, `ERROR`, `INT_MASK`, `READ_IDX`, `THROTTLE`, `TIMESTAMP`, and engine tracking.
- `union cvmx_pko_mem_queue_ptrs`, `cvmx_pko_mem_queue_qos`, `cvmx_pko_mem_iqueue_ptrs`, and `cvmx_pko_mem_iport_ptrs` encode the core queue-to-port/buffer relationships, tail/index state, static scheduling flags, and QoS masks.
- `union cvmx_pko_mem_port_rate0` and `cvmx_pko_mem_port_rate1` represent packet/word rate and limit settings for shaping.
- `union cvmx_pko_reg_cmd_buf` defines the command-buffer pool and element size.
- `union cvmx_pko_reg_crc_ctlx`, `cvmx_pko_reg_crc_enable`, and `cvmx_pko_reg_crc_ivx` define output CRC behavior.
- `union cvmx_pko_reg_error` and `cvmx_pko_reg_int_mask` expose parity, doorbell, current-zero, and loopback faults.
- `union cvmx_pko_reg_flags` carries the top-level enable/reset and performance-disable bits.
- `union cvmx_pko_reg_engine_inflight`, `cvmx_pko_reg_engine_inflight1`, `cvmx_pko_reg_engine_storagex`, and `cvmx_pko_reg_engine_thresh` expose scheduling engine occupancy and masks.
- Many unions provide silicon-specific layouts (`cn30xx`, `cn50xx`, `cn61xx`, `cn68xxp1`, etc.).

## Control flow
No executable code exists here, but the layout supports a standard PKO management flow:
1. Configure command-buffer pool/size and global flags.
2. Populate port, queue, iqueue, and iport mapping tables.
3. Optionally program rate-limit and throttle tables.
4. Use `READ_IDX` to select an indirect row, then read memory-table CSRs for stats or debug.
5. Monitor `ERROR`, `INT_MASK`, and engine occupancy registers while output is active.

## Dependencies
- Requires `CVMX_ADD_IO_SEG`, 64-bit integer types, and `__BIG_ENDIAN_BITFIELD`.
- Consumed directly by `cvmx-pko.h`, which adds the packet-send helpers and queue calculations.
- Depends on consumers understanding indirect access patterns such as programming `CVMX_PKO_REG_READ_IDX` before reading count/debug CSRs.

## Integration points
- Forms the backing hardware contract for every helper in `cvmx-pko.h`.
- Integrates with queue-management code, output scheduler setup, CRC policy, loopback packet handling, and port rate limiting.
- Connects to ingress-side concepts such as BPID/PKIND and to shared command-queue infrastructure through higher-level code.

## Risks
- The queue/port mapping tables are compact and stateful; an incorrect field write can silently redirect output traffic or corrupt queue pointers.
- Several registers are indirect-table windows, so stale `READ_IDX` state can make diagnostics read the wrong port or queue.
- Variant-specific sub-structs matter for counter width and field placement, especially on early CN3xxx/CN5xxx parts.
- Error and throttle bits are low-level flow-control mechanisms; incorrect assumptions here can cause stalls or packet drops without obvious compile-time signs.

## Test/build signals
- Build signal: successful compilation depends on shared Octeon types and model macros.
- Runtime signal: correct queue/port mapping, advancing packet/octet counters, and absence of persistent `REG_ERROR` bits validate the definitions.
- Diagnostic signal: if doorbell or parity faults appear, the relevant unions in this file are the primary decode source.
