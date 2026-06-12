# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/verify_pkcs7_sig.c

## Purpose
Tests `bpf_verify_pkcs7_signature` through map updates and fsverity/xattr file-open enforcement paths.

## Important APIs/Data Structures
Defines `struct data` with bounded data and signature buffers. Uses `test_verify_pkcs7_sig` and `test_sig_in_xattr` skeletons, keyring syscalls, `verify_sig_setup.sh`, `sign-file`, fsverity commands, `setxattr`, `bpf_map_update_elem`, and BPF BSS fields such as `monitored_pid`, `user_keyring_serial`, `system_keyring_id`, `digest`, and `sig_size`.

## Control Flow
The map test creates a temporary signing setup, loads the skeleton with a libbpf warning callback that can mark unsupported kfuncs, attaches, pushes unsigned, signed, denied, expired, corrupted, and module-signature data through `data_input`. The fsverity test creates signed files, loads an LSM skeleton, opens files under cases with no fsverity, missing signature xattr, valid xattr, and invalid xattr.

## Dependencies
Depends on PKCS7 kfunc support, kernel keyrings, fsverity support, `/lib/modules` optional signed module availability, helper scripts/binaries, xattr support, and skeletons `test_verify_pkcs7_sig.skel.h` and `test_sig_in_xattr.skel.h`.

## Integration Points
Integrates BPF kfunc signature verification with map update validation, LSM file-open hooks, userspace keyring permission/expiration behavior, fsverity metadata, and selftest skip handling.

## Risks
Environment dependency is high: missing kfunc, fsverity, signing tools, keyring permissions, module signature layout, or filesystem xattr support can skip or fail parts. The libbpf warning callback consumes varargs and is sensitive to exact warning strings.

## Test/Build Signals
Passing signals include successful setup/cleanup, expected map-update accept/reject outcomes, skip reporting when the kfunc or fsverity is unavailable, and open success/failure matching the fsverity xattr cases.
