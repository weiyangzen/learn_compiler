# Research: sources/linux/lib/crypto/tests/Kconfig

## Purpose
This Kconfig file defines selectable KUnit test modules for the crypto library and a helper option to enable all tested crypto library code.

## Important APIs/Data Structures
It defines tristate options such as `CRYPTO_LIB_AES_CBC_MACS_KUNIT_TEST`, `CRYPTO_LIB_BLAKE2B_KUNIT_TEST`, `CRYPTO_LIB_BLAKE2S_KUNIT_TEST`, and similar options for ChaCha20Poly1305, Curve25519, GHASH, MD5, ML-DSA, NH, Poly1305, POLYVAL, SHA1, SHA256, SHA512, SHA3, and SM3.  It also defines `CRYPTO_LIB_ENABLE_ALL_FOR_KUNIT`, `CRYPTO_LIB_BENCHMARK_VISIBLE`, and `CRYPTO_LIB_BENCHMARK`.

## Control Flow
Kconfig dependency resolution controls whether each test can be built.  Most tests depend on `KUNIT` plus the corresponding crypto library option, default to `KUNIT_ALL_TESTS`, and select benchmark visibility.  The all-enable option selects the underlying crypto libraries but does not itself enable the test modules.

## Dependencies
The options depend on KUnit and individual crypto library Kconfig symbols.  The BLAKE2s test intentionally depends only on KUnit because BLAKE2s is always built for `/dev/random`.

## Integration Points
The `Makefile` in the same directory maps these config symbols to concrete KUnit object files.  Kernel test configurations and `.kunitconfig` fragments use these symbols to include crypto library tests.

## Risks
Missing or overly broad dependencies can build tests without their target library or hide useful tests from `KUNIT_ALL_TESTS`.  Benchmark inclusion increases test runtime and log volume, so it is behind a separate option.

## Test/Build Signals
`scripts/kconfig` resolution and KUnit builds validate the options.  A config with `KUNIT_ALL_TESTS=y` should select these tests when dependencies are satisfied.
