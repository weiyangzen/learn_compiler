# Research: sources/linux/include/net/netns/smc.h

## Purpose
Defines SMC per-network-namespace statistics, fallback reason tracking, handshake control, and sysctl policy.

## Important APIs/Data Structures
`struct netns_smc` stores per-CPU SMC stats, a mutex-protected fallback reason pointer, handshake limit flag, optional sysctl header, optional BPF handshake-control pointer, and sysctls for autocorking, buffer type, testlink time, memory limits, link/connection maxima, and send/receive work requests.

## Control Flow
Namespace setup allocates stats and sysctls. SMC connection paths update stats and fallback reasons, consult handshake constraints and optional BPF control, and read buffer/link sysctl limits.

## Dependencies
Depends on mutexes, per-CPU allocation, sysctl, optional SMC handshake-control BPF, and SMC stats structures.

## Integration Points
Embedded in `struct net` for SMC protocol operation and tuning.

## Risks
Fallback reason state is mutex-protected and must not be read locklessly. Optional BPF control is RCU-protected. Sysctl limits can affect resource usage and connection establishment.

## Test/Build Signals
Runtime signals include per-namespace SMC stats, fallback reason updates, sysctl behavior, and handshake-control operation when enabled.
