# Research: sources/linux/net/mctp/Kconfig

## Purpose
`Kconfig` defines build-time configuration for the Linux MCTP core, its optional KUnit tests, and optional flow tracking support.

## Important APIs/Data Structures
- `menuconfig MCTP` enables core Management Component Transport Protocol support and depends on `NET`.
- `config MCTP_TEST` enables core KUnit tests, depends on built-in `MCTP=y` and `KUNIT=y`, selects `MCTP_FLOWS`, and defaults to `KUNIT_ALL_TESTS`.
- `config MCTP_FLOWS` is an internal boolean depending on `MCTP` and selecting `SKB_EXTENSIONS`.

## Control Flow
- Kconfig selections determine whether the MCTP object, test helper object, and flow-extension code compile.
- `MCTP_TEST` forces flow support so route tests can validate SKB flow extension behavior.

## Dependencies
- Depends on the kernel networking stack.
- Test configuration depends on KUnit.
- Flow support depends on skb extension infrastructure.

## Integration Points
- Consumed by `net/mctp/Makefile`.
- Preprocessor checks in `route.c`, `af_mctp.c`, and tests use `CONFIG_MCTP_TEST` and `CONFIG_MCTP_FLOWS`.

## Risks
- Tests require built-in MCTP (`MCTP=y`), not a module, which matters for KUnit configurations.
- `MCTP_FLOWS` is selected by tests but can also alter runtime behavior by attaching flow metadata to skbs.

## Test/Build Signals
- Enabling `MCTP_TEST` should compile and register `mctp-route` and `mctp-sock` KUnit suites.
- Enabling only `MCTP` builds the protocol core without tests.
