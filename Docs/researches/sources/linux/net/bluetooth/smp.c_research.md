# Research: sources/linux/net/bluetooth/smp.c

## Purpose
`smp.c` implements the Bluetooth Security Manager Protocol for LE and the BR/EDR SMP fixed channel. It negotiates pairing, derives legacy and Secure Connections keys, manages key distribution, handles user confirmation/passkey/OOB flows, and exposes registration hooks so each `hci_dev` gets SMP L2CAP listening channels.

## Important APIs and Data Structures
`struct smp_dev` is per-controller SMP state stored behind the root L2CAP channel. It holds local Secure Connections OOB material and long-lived CMAC/ECDH crypto transforms.

`struct smp_chan` is per-pairing-session state. It records pairing request/response bytes, random/confirm values, temporary key, key distribution masks, generated or received LTK/IRK/CSRK material, Secure Connections public keys/DHKey/MacKey, flags, method, and the security timeout work item.

The file exports or defines externally used APIs including `smp_register()`, `smp_unregister()`, `smp_conn_security()`, `smp_sufficient_security()`, `smp_user_confirm_reply()`, `smp_cancel_and_remove_pairing()`, `smp_irk_matches()`, `smp_generate_rpa()`, `smp_generate_oob()`, `smp_force_bredr()`, and optional `bt_selftest_smp()`.

Crypto helpers map to Bluetooth SMP primitives: `aes_cmac()`, `smp_f4()`, `smp_f5()`, `smp_f6()`, `smp_g2()`, `smp_h6()`, `smp_h7()`, legacy `smp_e()`, `smp_c1()`, `smp_s1()`, and address hash `smp_ah()`.

## Control Flow
Controller setup starts at `smp_register()`, which creates LE SMP and, when supported or forced, BR/EDR SMP root L2CAP channels through `smp_add_cid()`. Incoming fixed-channel connections are cloned by `smp_new_conn_cb()`, attached to a connection by `smp_ready_cb()`, and dispatched by `smp_recv_cb()` into `smp_sig_channel()`.

`smp_sig_channel()` validates command ordering through the `allow_cmd` bitmask, accepts only pairing/security requests without an existing session, and routes every SMP command to a typed handler such as pairing request/response, confirm/random, encryption info, identity info, public key, DHKey check, and keypress notify. Nonzero protocol reasons go through `smp_failure()`, which sends Pairing Failed when appropriate, reports management failure, and destroys the session.

Pairing setup creates `struct smp_chan` with per-session crypto contexts and starts a 30-second delayed-work security timer after each command send. Pairing command builders derive auth requirements and key distribution masks from HCI device flags, privacy state, Secure Connections support, OOB data, and requested security level.

Legacy pairing runs confirm/random checks and then derives an STK/LTK path. Secure Connections exchanges public keys, computes ECDH, derives MacKey/LTK through `f5`, selects association model, handles passkey rounds or numeric comparison/OOB, and validates DHKey checks before starting encryption or distributing keys.

Completion runs through key distribution helpers and `smp_notify_keys()`, then marks `SMP_FLAG_COMPLETE` before `smp_chan_destroy()`. Teardown cancels timers, reports management completion, frees sensitive crypto/key memory, removes incomplete keys, and drops the HCI connection hold.

## Dependencies
The implementation depends on Linux crypto APIs for AES-CMAC and NIST P-256 ECDH, Bluetooth HCI/L2CAP/mgmt internals, RCU list handling for stored keys, delayed work, random generation, debugfs for selftest output, and `ecdh_helper.h`.

It relies on protocol definitions from `smp.h`, connection and key storage types from Bluetooth core headers, and management callbacks such as `mgmt_smp_complete()` and `mgmt_auth_failed()`.

## Integration Points
`smp_register()` and `smp_unregister()` are called by HCI device lifecycle code. `smp_conn_security()` is the main entry point for other Bluetooth layers needing a target security level on an LE connection. `smp_user_confirm_reply()` bridges management/user-space confirmation, passkey, and OOB decisions back into an active SMP state machine.

The L2CAP fixed channel is integrated through `smp_root_chan_ops` and `smp_chan_ops`. Key material is integrated with HCI key lists and management notifications. Address privacy helpers are used by resolver and random private address generation paths.

## Risks
This file handles cryptographic protocol state and sensitive memory; incorrect zeroing, command ordering, or debug-key retention could weaken pairing. The `allow_cmd` state machine is central to rejecting out-of-order SMP PDUs and must stay synchronized with all handler transitions.

Timer, teardown, and workqueue interactions are concurrency-sensitive because command handlers, L2CAP teardown, encryption resume, and user replies can all observe `chan->data`. Secure Connections has many association models, so regressions may affect only specific IO capability/OOB/passkey combinations.

## Test and Build Signals
The file builds when Bluetooth SMP support is part of the Bluetooth stack and requires crypto algorithms `cmac(aes)` and `ecdh-nist-p256` at runtime. `CONFIG_BT_SELFTEST_SMP` enables known-answer selftests for debug keys and SMP crypto primitives through `bt_selftest_smp()`.

Useful validation signals are Bluetooth pairing selftests, LE Secure Connections pairing against devices with different IO capabilities, privacy/RPA generation checks, BR/EDR cross-transport pairing tests, and kernel lockdep/KASAN runs around L2CAP teardown and timeout paths.
