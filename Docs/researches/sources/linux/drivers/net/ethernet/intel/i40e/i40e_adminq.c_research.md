# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_adminq.c

## Purpose
i40e Admin Queue implementation. This file allocates and frees Admin Send Queue and Admin Receive Queue resources, programs queue registers, initializes firmware communication, derives hardware capabilities from firmware/API versions, submits AdminQ commands, cleans completions, and recycles receive events.

## Important APIs/Data Structures
- Public entry points include `i40e_init_adminq`, `i40e_shutdown_adminq`, `i40e_asq_send_command_atomic`, `i40e_asq_send_command`, `i40e_asq_send_command_atomic_v2`, `i40e_fill_default_direct_cmd_desc`, and `i40e_clean_arq_element`.
- Internal ring/resource helpers allocate/free ASQ and ARQ descriptor rings and DMA buffers, configure PF AdminQ registers, initialize/shutdown each queue, clean ASQ completions, test ASQ completion, set capability bits, and resume AQ after register reset.
- Uses `struct i40e_adminq_info`, `struct i40e_adminq_ring`, `struct i40e_asq_cmd_details`, `struct i40e_arq_event_info`, `struct i40e_dma_mem`, and `struct libie_aq_desc`.

## Control Flow
- `i40e_init_adminq()` validates queue sizes, sets the command timeout, initializes ASQ then ARQ, repeatedly queries firmware version if early timeouts occur, sets hardware capability bits, reads NVM/OEM version fields, rejects unsupported future major API versions, releases any stale NVM lock, and initializes NVM update state.
- ASQ/ARQ init paths allocate descriptor memory, allocate per-entry buffers or command detail arrays, program base/length/head/tail registers, verify base-address register reads, and mark ring counts active.
- Command submission locks `asq_mutex`, validates ring state and buffer size, applies command detail flags/cookies, cleans completed descriptors, copies the descriptor and optional indirect buffer to the ring, advances tail unless postponed, optionally waits for firmware head advancement, copies writeback data and indirect buffer back, stores AdminQ status, and returns Linux errno-style status.
- `i40e_clean_arq_element()` locks `arq_mutex`, compares firmware head with `next_to_clean`, copies the event descriptor and payload to caller buffers, restores the receive descriptor with its DMA buffer, advances tail and `next_to_clean`, reports pending count, and notifies NVM update wait handling.
- Shutdown optionally sends firmware queue shutdown, clears AQ registers, marks rings inactive, and frees DMA/virt memory.

## Dependencies
- Includes `linux/delay.h`, `i40e_alloc.h`, `i40e_register.h`, and `i40e_prototype.h`.
- Uses AdminQ structures/macros from `i40e_adminq.h`, command opcodes and flags from `i40e_adminq_cmd.h`, register macros from `i40e_register.h`, and hardware/NVM helpers declared through `i40e_prototype.h`.
- Depends on allocator helpers `i40e_allocate_dma_mem`, `i40e_allocate_virt_mem`, `i40e_free_dma_mem`, and `i40e_free_virt_mem`.

## Integration Points
- Probe and reset paths call `i40e_init_adminq()` before most firmware-mediated configuration can run.
- Common, NVM, DCB, PHY, filter, VSI, and virtchnl paths submit commands through the exported ASQ send functions.
- Interrupt/service code drains ARQ events through `i40e_clean_arq_element()`.
- Capability bits set here influence behavior in the broad driver contract from `i40e.h`.

## Risks
- Resource unwind paths must free exactly the allocations that succeeded; mismatched ASQ/ARQ cleanup can leak DMA memory or double-free rings.
- Command submission mixes synchronous, async, and postponed modes; invalid flag combinations are rejected, but caller misuse can leave commands queued without tail notification.
- Completion detection relies on firmware head pointer timing rather than descriptor DD bits; register reset or firmware stall yields `-EIO`.
- `hw->aq.asq_last_status` is shared state; the v2 API exists to snapshot it under lock, while older callers can race when reading it separately.
- ARQ recycling must restore buffer address and datalen before updating tail; ordering mistakes can make firmware write into invalid descriptors.

## Test/Build Signals
- Build signal: `i40e_adminq.o` is part of `i40e-y` and must resolve allocator, register, firmware, NVM, and debug helpers.
- Bring-up signals include successful firmware version query, populated API/FW/NVM versions, active ASQ/ARQ counts, and capability bits set according to MAC/API version.
- Command-path signals include correct AdminQ descriptor writeback, indirect buffer round-trip, AdminQ status mapping, and ARQ pending counts.
- Failure signals include `-EIO` from uninitialized queues, register verification failure, writeback timeout, critical AQ error, unsupported future API, and `-EALREADY` when no ARQ event is pending.
