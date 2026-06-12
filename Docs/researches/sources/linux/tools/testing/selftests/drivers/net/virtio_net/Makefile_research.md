# Research: sources/linux/tools/testing/selftests/drivers/net/virtio_net/Makefile

## Purpose
Build/install metadata for the virtio-net selftest group.

## Important APIs/Data Structures
Defines `TEST_PROGS = basic_features.sh`, `TEST_FILES = virtio_net_common.sh`, `TEST_INCLUDES` for net forwarding libraries, then includes `../../../lib.mk`.

## Control Flow
Kselftest infrastructure copies the shell test, common helper file, and included net libraries into the output/install context; no compiled binaries are produced here.

## Dependencies
Depends on kselftest `lib.mk` and the net library include paths listed in `TEST_INCLUDES`.

## Integration Points
Registers the virtio-net basic feature shell test with the broader drivers/net kselftest suite.

## Risks
If helper paths move, installed tests may lack runtime dependencies. The Makefile assumes the test is shell-only and that external environment provisioning supplies virtio interfaces.

## Test/Build Signals
`make -C tools/testing/selftests drivers/net/virtio_net` should stage `basic_features.sh` and `virtio_net_common.sh`; build failures are usually path or lib.mk issues.
