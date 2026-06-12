# Research: sources/linux/tools/testing/selftests/drivers/net/hw/ipsec_vxlan.py

## Purpose
tests VXLAN traffic protected with IPsec offload, checking xfrm offload capability, encapsulation behavior, and drop/statistics expectations.

## Important APIs/Data Structures
- Functions/classes: `xfrm`, `check_xfrm_offload_support`, `check_esp_hw_offload`, `get_tx_drops`, `setup_vxlan_ipsec`, `_vxlan_ipsec_variants`, `test_vxlan_ipsec_crypto_offload`, `main`.

## Control Flow
Initializes a kselftest network-driver environment, performs capability/setup checks, runs focused test functions such as xfrm, check_xfrm_offload_support, check_esp_hw_offload, get_tx_drops, setup_vxlan_ipsec, _vxlan_ipsec_variants, registers deferred cleanup, and exits through `ksft_exit` with skip/fail/pass state.

## Dependencies
- `import os`
- `from lib.py import ksft_run, ksft_exit, ksft_eq, ksft_ge`
- `from lib.py import ksft_variants, KsftNamedVariant, KsftSkipEx`
- `from lib.py import CmdExitFailure, NetDrvEpEnv, cmd, defer, ethtool, ip`
- `from lib.py import Iperf3Runner`
- `ip`
- `ethtool`
- `ping`
- `xfrm`
- `vxlan`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail. Additional local risks: JSON output parsing is sensitive to iproute2/kernel field changes.

## Test/Build Signals
Runtime signal is `ksft_run`/`ksft_exit` reporting from the Python kselftest library, with skips/xfails for unsupported hardware or missing features. The file has explicit skip paths for unavailable features.
