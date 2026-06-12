# Research: sources/linux/drivers/soundwire/stream.c

## Purpose
`stream.c` implements the common SoundWire stream runtime model and state machine. It allocates stream/master/slave/port runtime objects, validates and stores stream parameters, programs master and slave transport registers, performs bank switches including multi-link synchronization, prepares/enables/disables/deprepares ports, and exposes ASoC helper APIs for stream startup and shutdown.

## Important APIs and Data Structures
- Exported helpers: `sdw_alloc_stream()`, `sdw_release_stream()`, `sdw_startup_stream()`, `sdw_shutdown_stream()`, `sdw_stream_add_master()`, `sdw_stream_remove_master()`, `sdw_stream_add_slave()`, `sdw_stream_remove_slave()`, `sdw_prepare_stream()`, `sdw_enable_stream()`, `sdw_disable_stream()`, and `sdw_deprepare_stream()`.
- `sdw_rows`, `sdw_cols`, `sdw_find_row_index()`, and `sdw_find_col_index()` map MIPI frame dimensions to register indexes.
- Runtime nodes include `struct sdw_stream_runtime`, `struct sdw_master_runtime`, `struct sdw_slave_runtime`, and `struct sdw_port_runtime`.
- `sdw_get_slave_dpn_prop()` locates per-port slave capability data populated by MIPI DisCo readers.
- Bus callbacks used here include `compute_params`, `ops->set_bus_conf`, `ops->pre_bank_switch`, `ops->post_bank_switch`, and `port_ops` methods.

## Control Flow
Stream construction starts with `sdw_alloc_stream()` or `sdw_startup_stream()`. Slave and master DAIs add themselves with `sdw_stream_add_slave()` and `sdw_stream_add_master()`, which allocate runtime nodes under `bus_lock`, configure stream rate/bps/type/channel totals, allocate port nodes, and store port masks/numbers. Master runtime nodes are ordered by bus ID to prevent multi-bus lock deadlocks.

`sdw_prepare_stream()` verifies state, optionally increments bus bandwidth, calls bus `compute_params`, programs current/alternate bank parameters for all relevant master/slave ports, notifies master and slave drivers of bus config, switches banks, and prepares ports. `sdw_enable_stream()` programs params for already configured streams, writes channel-enable bits in the alternate bank, performs a bank switch, and marks the stream enabled. `sdw_disable_stream()` disables channels in one bank, marks disabled, programs params, bank-switches, then disables the previous bank too. `sdw_deprepare_stream()` deprepares ports, subtracts bandwidth, recomputes/programs params, and bank-switches.

Bank switching writes `SCP_FRAMECTRL_B0/B1` through broadcast transfers. In multi-link mode it uses deferred transfers under `msg_lock`, relies on master pre/post callbacks to arm and trigger hardware sync, waits for completion, then toggles current/next banks and frees deferred messages.

Port programming writes slave DPN port, block, sample, offset, grouping, lane, h-control, and channel enable registers. Master port programming delegates to the controller's `port_ops`. Port prepare may call slave driver callbacks, configure DPN interrupts, write prepare-control, and poll prepare-status when the simplified state machine is not supported.

## Dependencies
This file depends on SoundWire core register definitions, bus internals, Linux lists/mutexes/polling helpers, ASoC stream APIs, and controller/slave callbacks implemented by files such as Intel and Qualcomm master drivers. It assumes MIPI DisCo properties have been populated for slave ports before stream preparation.

## Integration Points
- Intel and Qualcomm DAI `hw_params` callbacks add masters to streams through this file.
- Codec/slave drivers add slave runtimes and receive bus/port prepare callbacks from this file.
- Controller drivers provide `compute_params` and `port_ops` used during prepare/enable/deprepare.
- Bus PM code may call stream operations during resume or BPT setup.
- ASoC startup/shutdown helpers attach a single `sdw_stream_runtime` to all DAIs in a PCM runtime.

## Risks
- State transitions are strict; calling APIs out of order returns `-EINVAL` and can leave partially allocated runtimes.
- Several allocation/configuration error paths do not fully unwind resources allocated earlier in the same function unless they happen in the explicit allocation block.
- `sdw_stream_add_master()` increments `stream->m_rt_count` only when ports are first allocated; mismatched add/remove sequences can skew multi-link decisions.
- Bank-switch error handling must free deferred message buffers exactly once across all buses.
- Port capability validation is incomplete, with TODOs for checking requested configurations against DisCo properties.
- Holding `bus_lock` while polling prepare status avoids interrupt-based completion and can make long firmware timeouts visible as stream-setup latency.

## Test and Build Signals
Tests should exercise all valid stream states: allocated, configured, prepared, enabled, disabled, deprepared, and released. Important runtime signals are correct bus bandwidth accounting, successful bank toggling, no multi-link deadlocks, successful channel prepare/deprepare with both simplified and full state machines, and correct cleanup after master/slave removal. Build coverage should include controllers with and without optional port callbacks, BPT streams, and multi-link-capable masters.
