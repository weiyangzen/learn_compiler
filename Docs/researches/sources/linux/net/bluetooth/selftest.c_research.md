# Research: sources/linux/net/bluetooth/selftest.c

## Purpose
`selftest.c` runs optional Bluetooth self-tests, primarily ECDH P-256 sample-vector validation and SMP self-tests, during Bluetooth module load or late kernel init depending on configuration.

## Important APIs/Data Structures
- Static `__initconst` vectors store ECDH private keys, public keys, and expected DH keys for three sample cases.
- `test_ecdh_sample()` sets private keys with `set_ecdh_privkey()`, computes secrets with `compute_ecdh_secret()`, and compares both sides against the expected key.
- `test_ecdh()` allocates a `crypto_kpp` transform for `ecdh-nist-p256`, runs samples, records duration, logs pass/fail, and creates `selftest_ecdh` debugfs output.
- `run_selftest()` runs ECDH and `bt_selftest_smp()`.
- `bt_selftest()` is exported only for the Bluetooth-as-module selftest case; built-in Bluetooth uses a `late_initcall()`.

## Control Flow
When `CONFIG_BT_SELFTEST_ECDH` is enabled, `test_ecdh()` performs crypto allocation, vector validation, timing, debugfs result publication, and error return. When disabled, `test_ecdh()` is an inline success stub. `run_selftest()` logs start/finish, stops on ECDH failure, and otherwise runs SMP tests. If Bluetooth is a module and selftest is enabled, module init can call `bt_selftest()`; if Bluetooth is built in, a late initcall runs after Bluetooth and crypto subsystem initialization.

## Dependencies
The file depends on debugfs, Bluetooth logging, HCI core debugfs root, local `ecdh_helper.h`, SMP selftest declarations from `smp.h`, and the crypto KPP API. It is gated by `CONFIG_BT_SELFTEST` and `CONFIG_BT_SELFTEST_ECDH`.

## Integration Points
`selftest.h` exposes `bt_selftest()` to Bluetooth initialization. The result of the ECDH test is visible through `bt_debugfs/selftest_ecdh`. SMP testing is delegated to `bt_selftest_smp()`.

## Risks
If crypto initialization is unavailable when this runs, ECDH allocation fails; the built-in path deliberately uses `late_initcall()` to avoid subsystem ordering conflicts. Debugfs file creation assumes `bt_debugfs` is usable. The ECDH failure path must free the crypto transform; in this snapshot, `crypto_free_kpp(tfm)` is only on the success path after all samples, so early sample failures deserve review for resource cleanup.

## Test/Build Signals
Build with `CONFIG_BT_SELFTEST` and `CONFIG_BT_SELFTEST_ECDH` both enabled and disabled, for Bluetooth built-in and module cases. Runtime signals are kernel log messages for start/finish/pass/fail and the contents of the `selftest_ecdh` debugfs file.
