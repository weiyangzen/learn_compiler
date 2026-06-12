# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hnae3.c

## Purpose
`hnae3.c` implements the HNAE3 framework registry. It tracks AE algorithms, AE devices, and clients, matches PCI devices to algorithms, initializes/uninitializes AE devices, instantiates/uninstantiates KNIC/ROCE clients, serializes framework list mutations, and exports framework registration APIs.

## Important APIs/Data Structures
Global lists are `hnae3_ae_algo_list`, `hnae3_client_list`, and `hnae3_ae_dev_list`. Public exports include `hnae3_unregister_ae_algo_prepare()`, unload lock helpers, `hnae3_set_client_init_flag()`, `hnae3_register_client()`, `hnae3_unregister_client()`, `hnae3_register_ae_algo()`, `hnae3_unregister_ae_algo()`, `hnae3_register_ae_dev()`, and `hnae3_unregister_ae_dev()`. The code operates on `struct hnae3_ae_algo`, `struct hnae3_ae_dev`, and `struct hnae3_client`, using bit flags such as `HNAE3_DEV_INITED_B`, `HNAE3_KNIC_CLIENT_INITED_B`, and `HNAE3_ROCE_CLIENT_INITED_B`.

## Control Flow
Clients register through `hnae3_register_client()`, which rejects duplicate client types, appends the client, and initializes it on every already-initialized compatible AE device. AE algorithms register through `hnae3_register_ae_algo()`, which appends the algorithm, matches existing AE devices by PCI ID, initializes matching devices through algorithm ops, marks them initialized, and then instantiates all compatible clients. AE devices register through `hnae3_register_ae_dev()`, which appends the device, finds a matching algorithm, initializes the AE device if possible, marks it initialized, then instantiates clients. Unregister paths reverse this order by uninitializing clients first, then AE devices, clearing flags, and removing list nodes.

## Dependencies
The file includes Linux list and spinlock headers and `hnae3.h`. It uses mutexes for the framework list lock and unload serialization, PCI ID matching, optional SR-IOV disable during algorithm-unregister preparation, device logging, module metadata, and exported symbols for other HNS3 modules.

## Integration Points
PF/VF hardware drivers register as AE algorithms/devices, while netdev and ROCE functions register as clients. This framework decides when the HNS3 netdev client can bind to a PCI AE device and when teardown should stop clients before hardware ops disappear. The Makefile builds this as `hnae3.o` under `CONFIG_HNS3`.

## Risks
List operations are serialized by one mutex, but callbacks invoked under that mutex must avoid reentering registration paths in ways that deadlock. Duplicate AE algorithm names are not checked, and client duplicate detection is only by type. Registration tolerates some per-port client initialization failures and continues, which can leave partial availability. Unregister assumes list membership; calling unregister for a non-registered AE algo would make `list_del()` unsafe. SR-IOV disable in unregister preparation is conditional and locks PCI device state.

## Test/Build Signals
Build signals include successful exports and module link with PF/VF/client modules. Runtime validation includes module load/unload order tests, PF/VF probe with algorithm registered before and after AE device registration, KNIC/ROCE client registration after hardware probe, SR-IOV disable on algorithm unload, and clean unregister without stale client-init flags.
