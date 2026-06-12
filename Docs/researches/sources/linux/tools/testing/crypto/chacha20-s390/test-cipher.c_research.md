# Research: sources/linux/tools/testing/crypto/chacha20-s390/test-cipher.c

## Purpose

`test-cipher.c` is a loadable kernel module that self-tests s390 ChaCha20 crypto output against generic/lib ChaCha20 behavior for a configurable plaintext size.

## Important APIs/Data Structures

Module parameters `size` and `debug` control plaintext length and logging detail. `struct skcipher_def` stores crypto transform, request, scatterlists, completion, and result state. `test_lib_chacha()` produces reference output through library ChaCha routines. `test_skcipher()` allocates and drives a named skcipher implementation. `test_skcipher_encdec()` performs encrypt/decrypt request submission and waits for completion. `chacha_s390_test_init()` allocates buffers, fills test data, runs comparisons, and returns status.

## Control Flow

On module init, the test allocates plaintext, ciphertext, and revert buffers, computes a generic reference, runs crypto API encryption/decryption paths for target algorithms, compares outputs, logs diagnostics, frees resources, and returns. Module exit is effectively a cleanup placeholder because tests run during init.

## Dependencies

The module depends on the kernel crypto API, skcipher API, scatterlists, ChaCha library helpers, module parameters, and s390 ChaCha provider availability. It is built as an external module by the sibling Makefile.

## Integration Points

`run-tests.sh` repeatedly loads this module with different `size` values. The module integrates with crypto provider selection by algorithm name, letting it compare generic and hardware/native implementations under the same API.

## Risks

Large `size` values allocate substantial kernel memory. Async crypto completion and error paths must release requests, transforms, and buffers correctly. The test reports via dmesg and module init return, so automation must interpret kernel logs. Provider names or availability can differ by kernel config.

## Test/Build Signals

Build success produces `test_cipher.ko`. Runtime pass/fail is visible in dmesg after insmod. The `debug` parameter increases output detail, and failures in allocation, crypto allocation, request submission, or buffer comparison are reported during module init.
