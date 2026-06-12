# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/params.c

## Purpose
Calculates and builds mlx5e channel, RQ, SQ, CQ, ICOSQ, async ICOSQ, XDP, and XSK parameters from device capabilities and user-visible mlx5e settings. It is the central translation layer from policy flags/MTU/XDP/XSK/LRO state to firmware queue contexts.

## Important APIs/Data Structures
Uses parameter structs declared in `params.h`: `mlx5e_rq_param`, `mlx5e_sq_param`, `mlx5e_cq_param`, `mlx5e_channel_param`, and `mlx5e_rq_opt_param`. Major APIs include MPWRQ page/UMR/stride sizing helpers, RX linearity checks, RQ type initialization, validation, CQ/SQ/RQ builders, SHAMPO sizing, LRO timeout selection, and channel builders.

## Control Flow
The file first derives striding RQ memory mapping mode: aligned MTT, unaligned KSM, oversized KLM, or triple KSM. It then computes WQE size, pages per WQE, RQ length, stride size/count, headroom, and linear/non-linear skb feasibility. `mlx5e_build_rq_params()` chooses striding RQ when supported and beneficial. Queue builders fill firmware context fields with log sizes, PD, padding mode, CQ compression format, SHAMPO settings, and NUMA placement. `mlx5e_build_channel_param()` builds the normal RQ, TX SQ, XDP SQ, ICOSQ, and async ICOSQ in order.

## Dependencies
Depends on `en/params.h`, `en/txrx.h`, `en/port.h`, acceleration headers for IPsec/PSP/TLS, DIM, page_pool, XDP socket, netdev queue config, and many mlx5 firmware capability macros.

## Integration Points
Used by channel open paths, PTP queue builders, QoS SQ opening, XSK channel setup, and validation before applying mlx5e params. It integrates with XDP, AF_XDP, SHAMPO packet merge, CQE compression, kTLS RX, PSP, IPsec, and Geneve offload decisions.

## Risks
Many calculations depend on log2 sizes, firmware caps, page size, and unsigned arithmetic; off-by-one or underflow can produce invalid queue contexts. XSK and MPWRQ sizing is especially sensitive because ICOSQ space must cover possible future XSK activation. Capability mismatches usually surface as `-EOPNOTSUPP` or `-EINVAL` before queue creation.

## Test/Build Signals
Build coverage requires all included acceleration and networking headers. Runtime signals include successful channel open across MTU/page-size/XDP/XSK combinations, warnings for invalid MPWRQ parameters, and expected RQ type/CQE compression output from `mlx5e_params_print_info()`.
