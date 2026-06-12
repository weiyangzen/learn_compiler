# Research: sources/linux/arch/sparc/include/asm/ldc.h

## Purpose
Declares the Logical Domain Channel (LDC) software interface used by SPARC64 logical-domain guests for channel lifecycle, packet I/O, shared-memory mapping, and exported descriptor rings.

## Important APIs/Data Structures
- Global domaining controls: `ldom_domaining_enabled`, `ldom_set_var`, `ldom_reboot`, `ldom_power_off`.
- `struct ldc_channel_config` with callback, MTU, IRQs, mode, and debug flags.
- Channel lifecycle APIs: `ldc_alloc/free`, `ldc_bind/unbind`, `ldc_connect/disconnect`, `ldc_state`, `ldc_set_state`, `ldc_rx_reset`.
- Data and mapping APIs: `ldc_write/read`, `ldc_map_sg`, `ldc_map_single`, `ldc_unmap`, `ldc_copy`, `ldc_alloc_exp_dring`, `ldc_free_exp_dring`.
- `struct ldc_trans_cookie` plus convenience wrappers `ldc_get_dring_entry` and `ldc_put_dring_entry`.

## Control Flow
Drivers allocate a channel, bind hypervisor-visible TX/RX queues, optionally complete a handshake with `ldc_connect`, then react to callback events for reset, link-up, and receive readiness. Data transfer can be direct packet I/O or copy/map operations over exported shared memory and descriptor rings.

## Dependencies
- Includes `asm/hypervisor.h`.
- Depends on scatterlists and lower-level hypervisor LDC services.

## Integration Points
Virtual console, virtual network/storage, and other logical-domain transport drivers build directly on this contract.

## Risks
State-machine correctness is the main risk: RAW and non-RAW channels differ, reset handling is mandatory, and mapping permissions must stay aligned with hypervisor expectations. Cookie misuse can expose or corrupt shared memory.

## Test/Build Signals
Build signal is successful SPARC64 LDC driver compilation. Runtime signals are successful bind/connect sequences, event callbacks, and stable shared-memory transfers across logical domains.
