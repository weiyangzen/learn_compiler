# Research: sources/gcc/libgomp/oacc-plugin.h

## Purpose
Declares the plugin-facing OpenACC helper API exported by libgomp. It is a thin ABI header that exposes just enough runtime state and callback access for plugins to cooperate with the OpenACC subsystem.

## Important APIs/Data Structures
- `GOMP_PLUGIN_async_unmap_vars`
- `GOMP_PLUGIN_goacc_thread`
- `GOMP_PLUGIN_acc_thread`
- `GOMP_PLUGIN_acc_default_dim`
- `GOMP_PLUGIN_goacc_profiling_dispatch`
- Includes `oacc-int.h` and `acc_prof.h`, so plugin code sees `struct goacc_thread`, `acc_prof_info`, `acc_event_info`, and `acc_api_info`.

## Control Flow
- This header is declarative only. It defines the signatures plugins must call into and therefore the expected data/control handoff between plugin code and libgomp runtime internals.

## Dependencies
- `oacc-int.h`
- `acc_prof.h`

## Integration Points
- Included by plugin implementations and by `oacc-plugin.c`, which supplies the definitions.
- Bridges plugin code to libgomp internals without making the full runtime header surface public.

## Risks
- Because it includes `oacc-int.h`, plugin consumers may end up coupled to internal structs more tightly than ideal.
- Signature changes are ABI breaks for out-of-tree plugins.

## Test/Build Signals
- Simple header with include guard only; build-time validation mostly comes from plugin compilation.
- The exposed profiling dispatch signature implies plugin/profile-tool interoperability expectations.
