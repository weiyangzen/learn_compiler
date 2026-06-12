# Research: sources/linux/tools/testing/selftests/drivers/net/hw/xsk_reconfig.py

## Purpose
This test targets AF_XDP zerocopy reconfiguration races, especially on virtio-net. It binds an XDP socket without filling the ring and then exercises XDP program attach/detach and RX ring resizing while the socket is active.

## Important APIs and Data Structures
The script invokes the shared `xdp_helper` binary to probe AF_XDP support and bind a socket to `cfg.ifindex` and queue 0 in zerocopy mode. It uses `xdp_dummy.bpf.o` for attach/detach and `ethtool -g/-G` for RX ring size inspection and resizing.

## Control Flow
`main()` enters `NetDrvEnv` on a real interface and runs `check_xdp_bind()` and `check_rx_resize()`. `setup_xsk()` first probes helper support, then runs the helper in background. One case attaches and removes an XDP program while the socket is bound; the other halves and restores RX ring entries.

## Dependencies
The test depends on AF_XDP, zerocopy support, the `xdp_helper` binary, `xdp_dummy.bpf.o`, ethtool ring operations, and generally a virtio-net setup with appropriate IOMMU configuration for zerocopy.

## Integration Points
It stresses interactions among AF_XDP socket lifetime, XDP program attachment, driver RX ring reconfiguration, and delayed refill work in the driver.

## Risks
Unsupported AF_XDP or zerocopy bind is treated as skip. The RX ring is restored by a second `ethtool -G` call within the active socket scope; if the first resize succeeds and the second fails, ring state could be left changed. The test is intentionally race-oriented and may not reproduce every timing-sensitive issue.

## Test and Build Signals
Success is no deadlock or command failure while binding AF_XDP, toggling XDP, and resizing RX rings. Skips identify unsupported AF_XDP, helper creation failure, or zerocopy bind failure.
