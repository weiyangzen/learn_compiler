# Research: sources/linux/include/linux/platform_data/dsa.h

## Purpose
This header defines legacy platform data for Distributed Switch Architecture switch chips. It maps switch ports to network devices and names their roles.

## Important APIs/data structures
- `DSA_MAX_PORTS` fixes the platform-data array size at 12 ports.
- `struct dsa_chip_data` contains `netdev[DSA_MAX_PORTS]`, optional `eeprom_len`, and `port_names[DSA_MAX_PORTS]`.
- Port names use conventions described in the header: `cpu` for the CPU-facing port, `dsa` for inter-switch links, `NULL` for unused ports, and other strings for physical user ports.

## Control flow
Platform setup fills per-port device references and names. The DSA core/driver reads the table during switch setup to identify CPU, cascade, physical, and unused ports, then creates the corresponding network-facing objects.

## Dependencies
The header only forward-declares `struct device`, keeping the platform-data ABI small.

## Integration points
Board files, DSA switch drivers, network device references, and optional EEPROM support integrate through `struct dsa_chip_data`.

## Risks
Port role strings are convention-based, so typos can misclassify CPU or DSA links. The fixed 12-port maximum limits this legacy pdata form. Device-pointer lifetime must be valid when DSA consumes the table.

## Test/build signals
Build signals include DSA users compiling with the fixed arrays. Runtime signals include correct port enumeration, CPU-port binding, optional EEPROM size handling, and traffic passing through named physical ports.
