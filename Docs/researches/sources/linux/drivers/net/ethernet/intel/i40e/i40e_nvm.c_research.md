# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_nvm.c

## Purpose

`i40e_nvm.c` implements Shadow RAM/NVM access for the Intel i40e shared code. It initializes NVM metadata, arbitrates the firmware-owned NVM resource, reads Shadow RAM through either direct SRCTL registers or Admin Queue commands, writes/erases NVM through Admin Queue commands, calculates and validates the software checksum, and drives the multi-command NVM update state machine used by higher-level update tooling.

The file treats NVM as the flash region mapped into Shadow RAM. Normal reads may use direct hardware registers, while update and write operations are routed through firmware Admin Queue operations so ownership, write completion, and follow-up events can be coordinated.

## Important APIs/Data Structures

- `i40e_init_nvm(struct i40e_hw *hw)`: reads `I40E_GLNVM_GENS` for Shadow RAM size and `I40E_GLNVM_FLA` for programming mode. It sets `hw->nvm.sr_size`, timeout, and `blank_nvm_mode`.
- `i40e_acquire_nvm()` / `i40e_release_nvm()`: wrap `i40e_aq_request_resource()` and `i40e_aq_release_resource()` for `I40E_NVM_RESOURCE_ID`, including timeout polling and rare release retry handling.
- `i40e_read_nvm_word()` and `i40e_read_nvm_buffer()`: exported read APIs. They select SRCTL or Admin Queue access based on hardware capability bits and acquire the NVM lock when required.
- `i40e_read_nvm_module_data()`: resolves a module pointer and reads a data block inside a Shadow RAM module after validating pointer values and pointer type.
- `i40e_update_nvm_checksum()` / `i40e_validate_nvm_checksum()`: calculate, write, and verify the NVM software checksum.
- `i40e_nvmupd_command()`: exported dispatcher for NVM update commands represented by `struct i40e_nvm_access`.
- `i40e_nvmupd_check_wait_event()` and `i40e_nvmupd_clear_wait_state()`: bridge Admin Queue completion events back into the NVM update state machine.

Important state lives inside `struct i40e_hw`: `hw->nvm`, `hw->caps`, `hw->aq`, `hw->nvm_wb_desc`, `hw->nvm_buff`, `hw->nvm_aq_event_desc`, `hw->nvmupd_state`, `hw->nvm_wait_opcode`, and `hw->nvm_release_on_done`.

## Control Flow

Initialization starts in `i40e_init_nvm()`. The code derives the Shadow RAM size from `I40E_GLNVM_GENS_SR_SIZE_MASK`, converts it to words, and rejects blank programming mode by setting `blank_nvm_mode` and returning `-EIO`.

Read flow has two paths. The SRCTL path polls `I40E_GLNVM_SRCTL_DONE_MASK`, writes an address/start request into `I40E_GLNVM_SRCTL`, waits again, then extracts `I40E_GLNVM_SRDATA_RDDATA_MASK`. The Admin Queue path validates sector-sized limits, prevents sector-boundary crossing, calls `i40e_aq_read_nvm()`, then converts little-endian returned words. Public read functions add resource locking depending on `I40E_HW_CAP_NVM_READ_REQUIRES_LOCK` and `I40E_HW_CAP_AQ_SRCTL_ACCESS_ENABLE`.

Checksum flow allocates a sector buffer, reads the VPD and PCIe alternate autoload module pointers, scans the Shadow RAM in sector-sized chunks, skips the checksum word plus VPD/PCIe alternate regions, and computes `I40E_SR_SW_CHECKSUM_BASE - sum`. Validation acquires the NVM read resource before calculating and comparing the stored checksum word.

NVM update flow starts with `i40e_nvmupd_validate_command()`, which classifies `struct i40e_nvm_access` into an `enum i40e_nvmupd_cmd` based on command, transaction bits, module field, and data size. `i40e_nvmupd_command()` handles status reads immediately, otherwise serializes state transitions with `hw->aq.arq_mutex`. The state handlers accept only valid commands for their current state:

- `INIT`: allows standalone reads, first reads/writes, erase, checksum, and generic Admin Queue execution.
- `READING`: holds NVM ownership across read continuations until an LCB command releases it.
- `WRITING`: holds write ownership across continuation writes/checksum updates; failed EBUSY writes can trigger one semaphore-expiry reacquire/retry path.
- `INIT_WAIT` and `WRITE_WAIT`: reject new work with `-EBUSY` until an expected Admin Queue event arrives or offset `0xffff` clears the wait.

Completion events are matched by opcode in `i40e_nvmupd_check_wait_event()`, which stores the Admin Queue descriptor and calls `i40e_nvmupd_clear_wait_state()` to release NVM ownership when requested and move the state back to `INIT`, `WRITING`, or `ERROR`.

## Dependencies

This file includes `linux/bitfield.h`, `linux/delay.h`, `i40e_alloc.h`, and `i40e_prototype.h`. It depends heavily on register access helpers `rd32()`/`wr32()`, Admin Queue helpers declared in `i40e_prototype.h`, allocation helpers `i40e_allocate_virt_mem()`/`i40e_free_virt_mem()`, debug logging through `i40e_debug()`, firmware status conversion through `i40e_aq_rc_to_posix()`, and constants/register definitions such as `I40E_GLNVM_*`, `I40E_SR_*`, and NVM transaction masks.

Kernel facilities used here include delays (`udelay`, `usleep_range`), bit tests, endian conversion, mutex locking through `hw->aq.arq_mutex`, and integer bitfield extraction.

## Integration Points

The exported APIs are declared in `i40e_prototype.h` and are intended for shared-code users during device initialization, diagnostics, firmware/NVM update workflows, and reset handling. Admin Queue events must call `i40e_nvmupd_check_wait_event()` for pending NVM update commands to leave wait states. Code that calls `i40e_update_nvm_checksum()` is expected to already own the NVM write resource and to release ownership after the update completion event.

The file integrates with firmware via Admin Queue opcodes for resource acquire/release, NVM read/write/erase, and generic AQ command execution. It also integrates directly with hardware for Shadow RAM read-only access through `I40E_GLNVM_SRCTL` and `I40E_GLNVM_SRDATA`.

## Risks

- Incorrect locking or missed Admin Queue completion events can leave the NVM update state machine in a wait state or leak NVM ownership.
- The SRCTL direct-read path requires strict polling of the done bit; timeout failures return `-EIO` and may indicate hardware or firmware synchronization issues.
- Admin Queue reads/writes cannot exceed one sector or cross sector boundaries. Callers must expect partial read counts in `*words`.
- `i40e_read_nvm_module_data()` rejects external-module pointers and uninitialized pointer sentinel values; callers must distinguish invalid module layout from I/O failure.
- Checksum calculation skips maximum-sized VPD and PCIe alternate areas by convention. Any change to layout constants would directly affect checksum compatibility.
- `i40e_nvmupd_get_aq_result()` assumes `hw->nvm_buff.va` is valid when a data payload is copied. The buffer is allocated during AQ execution only if needed.
- The write-state retry path depends on global device timer comparison against `hw->nvm.hw_semaphore_timeout`; timer wrap or stale timeout state would affect retry behavior.

## Test/Build Signals

Build-sensitive signals include the availability and exact signatures of the Admin Queue prototypes, NVM transaction enums/constants, `struct i40e_hw` members, and register macros. Compile failures would likely surface as missing fields in `hw->nvm`, `hw->aq`, `hw->nvm_buff`, or missing NVM command enum values.

Runtime validation signals include successful NVM initialization in normal programming mode, successful checksum validation, correct NVM update status transitions, AQ completion events clearing wait states, and absence of debug messages for sector-boundary violations, failed resource acquisition, or SRCTL done-bit timeouts. There are no local unit tests in this file; meaningful testing requires driver build coverage plus hardware or mocked Admin Queue/NVM access paths.
