# Research: sources/linux/lib/of-reconfig-notifier-error-inject.c

## Purpose
`of-reconfig-notifier-error-inject.c` adapts the generic notifier error-injection helper to Open Firmware reconfiguration events.

## Important APIs/Data Structures
- Module parameter `priority` controls notifier registration priority.
- `reconfig_err_inject` lists OF reconfiguration actions such as attach/detach node and add/remove/update property.
- `dir` stores the debugfs subtree returned by `notifier_err_inject_init()`.

## Control Flow
Module init creates the `OF-reconfig` debugfs subtree under the shared notifier injector directory, then registers `reconfig_err_inject.nb` with `of_reconfig_notifier_register()`. On registration failure it removes the debugfs subtree. Module exit unregisters the notifier and removes debugfs state.

## Dependencies
The file depends on OF notifier definitions from `linux/of.h`, module parameters, debugfs cleanup via the shared helper, and `notifier-error-inject.h`.

## Integration Points
OF dynamic reconfiguration code invokes the registered notifier block; test code can write error values under debugfs to force selected OF reconfiguration operations to fail.

## Risks
The shared top-level `notifier_err_inject_dir` must exist before this module initializes. A priority that runs the injector before or after other notifiers changes which observers see the injected failure. Only listed OF events are controllable.

## Test/Build Signals
Build coverage requires OF reconfiguration notifier symbols and the shared error-inject helper. Runtime signals include the `OF-reconfig/actions/*/error` debugfs files and negative notifier returns during targeted OF reconfiguration events.

