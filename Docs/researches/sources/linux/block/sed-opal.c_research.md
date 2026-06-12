# Research: sources/linux/block/sed-opal.c

## Purpose
Implements the kernel-side command engine for TCG Opal self-encrypting drives. It handles device discovery, session setup/teardown, tokenized command construction, response parsing, key retrieval, userspace ioctls, locking-range management, MBR shadowing, SUM configuration, secure erase flows, and suspend/resume unlock restoration.

## Important APIs/Data Structures
- Device lifecycle: `init_opal_dev()`, `free_opal_dev()`, `check_opal_support()`.
- Userspace entrypoint: `sed_ioctl(struct opal_dev *dev, unsigned int cmd, void __user *arg)`.
- Command pipeline: `cmd_start()`, `cmd_finalize()`, `finalize_and_send()`, `opal_send_recv()`, `parse_and_check_status()`.
- Discovery/status parsing: `opal_discovery0_step()`, `opal_discovery0_end()`, `response_parse()`, `response_get_*()`.
- Session helpers: `start_generic_opal_session()`, `start_auth_opal_session()`, `end_opal_session()`.
- Operation wrappers: `opal_take_ownership()`, `opal_lock_unlock()`, `opal_setup_locking_range()`, `opal_reverttper()`, `opal_revertlsp()`, `opal_activate_lsp()`, `opal_reactivate_lsp()`, `opal_generic_read_write_table()`, `opal_stack_reset()`.
- Key handling: `update_sed_opal_key()`, `read_sed_opal_key()`, `opal_get_key()`, `sed_opal_keyring`.
- Core state: `struct opal_dev`, `struct parsed_resp`, `struct opal_resp_tok`, `struct opal_step`, `struct opal_suspend_data`.

## Control Flow
Initialization allocates DMA-safe command/response buffers, probes Opal support through Discovery0, and stores capability flags plus geometry and COMID in `struct opal_dev`. Most operations follow the same pattern: resolve an authentication key if needed, lock `dev_lock`, reset transient session state, run `execute_steps()` over a small array of `opal_step` callbacks, then unlock. `execute_steps()` always performs an initial Discovery0 to refresh capabilities and COMID, then executes each stateful step; if a later step fails, it attempts to close the session safely. Command builders append Opal tokens into a 2 KiB buffer while checking available space; `cmd_finalize()` closes the parameter list, appends end-of-data/method-status framing, aligns the packet, and fills transport header lengths. Responses are parsed into lightweight token descriptors so later helpers can fetch integers, byte strings, column values, and method-status codes without re-copying payload bytes. High-level operations compose these primitives into flows such as ownership transfer, SID/Admin1 password rotation, locking-range setup, generic table reads/writes, SUM status retrieval, stack reset, and suspend-resume unlock replay from the saved-key list.

## Dependencies
- Block layer and ioctl interfaces.
- Opal protocol definitions from `opal_proto.h`, UAPI `linux/sed-opal.h`, and internal `linux/sed-opal.h`.
- Kernel keyring APIs plus `linux/sed-opal-key.h` for persistent key store hooks.
- Userspace copy helpers, mutexes, lists, memory allocation, and capability checks.

## Integration Points
- Exposed to block drivers through `init_opal_dev()`, `free_opal_dev()`, `sed_ioctl()`, and `opal_unlock_from_suspend()`.
- Talks to hardware through an injected `sec_send_recv` callback and TCG security protocols `SECP_01` and `SECP_02`.
- Uses a dedicated `.sed_opal` keyring and optionally an external key store (`sed_read_key()` / `sed_write_key()`).
- Converts ioctl payloads from userspace structures into Opal transactions and copies result structures back out.

## Risks
- The implementation is stateful and protocol-heavy; malformed device responses can fail token parsing, produce status mismatches, or leave sessions half-open if controller behavior diverges from assumptions.
- Buffer-space accounting is careful but manual; any future command-extension bug could cause malformed packets or truncation.
- Some operations intentionally trust capability flags learned from Discovery0, so devices with inconsistent feature descriptors can fail later in deeper flows.
- Saved suspend keys reduce relock friction but concentrate sensitive material in kernel memory until cleanup or device free.

## Test/Build Signals
- Build depends on Opal protocol headers, keyring support, and block ioctl infrastructure.
- Runtime validation should cover Discovery0 parsing, authenticated and unauthenticated session flows, table read/write chunking, stack reset behavior, lock/unlock transitions, SUM operations, and suspend/resume unlock replay.
- The file emits detailed debug traces under `pr_debug`, which are useful for protocol-level regression work even though there are no self-tests here.
