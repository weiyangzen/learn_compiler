# Research: sources/linux/kernel/module/signing.c

## Purpose
This file enforces or evaluates module signature policy. It detects appended PKCS#7 module signatures, verifies them against the kernel keyrings, updates `load_info`, and decides whether unsigned or unverifiable modules may load.

## Important APIs/Data Structures
Public/internal APIs are `is_module_sig_enforced()`, `set_module_sig_enforced()`, `mod_verify_sig()`, and `module_sig_check()`. Important state includes the `sig_enforce` module parameter, `struct module_signature`, `MODULE_SIGNATURE_MARKER`, `load_info.len`, and `load_info.sig_ok`.

## Control Flow
`module_sig_check()` rejects mangled modules with ignored version/vermagic flags from signature verification, looks for the signature marker at the end of the module, strips the marker, and calls `mod_verify_sig()`. `mod_verify_sig()` copies the signature trailer, validates its structure with `mod_check_sig()`, shortens `info->len` to exclude the signature, and calls `verify_pkcs7_signature()`. Missing unsupported or untrusted signatures are fatal only when signature enforcement or lockdown requires it; malformed signatures are fatal.

## Dependencies
The file depends on public-key crypto, PKCS#7 verification, security lockdown hooks, module signature format helpers, and uapi module flags. It is compiled under `CONFIG_MODULE_SIG`.

## Integration Points
`load_module()` calls `module_sig_check()` before ELF parsing so signature length adjustment happens before bounds checks. `module_augment_kernel_taints()` later uses `info->sig_ok` to mark unsigned modules when allowed.

## Risks
Allowing ignored modversions or vermagic with signed modules would invalidate the signature’s meaning, so the mangled-module guard is important. Error classification must distinguish policy-allowed missing signatures from malformed data. `info->len` mutation affects all downstream ELF validation.

## Test/Build Signals
Build inclusion requires `CONFIG_MODULE_SIG`. Runtime signals include acceptance of valid signed modules, `-EKEYREJECTED` for unsigned modules under enforcement, lockdown failures when policy disallows unsigned modules, and `TAINT_UNSIGNED_MODULE` when unsigned modules are allowed.
