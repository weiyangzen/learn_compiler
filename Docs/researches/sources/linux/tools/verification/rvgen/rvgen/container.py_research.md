# Research: sources/linux/tools/verification/rvgen/rvgen/container.py

## Purpose

`container.py` generates a kernel RV monitor container skeleton.

## Important APIs/Data Structures

`Container` extends `generator.RVGenerator`, sets `template_dir = "container"`, and implements `fill_model_h()` and `fill_kconfig_tooltip()`.

## Control Flow

Initialization records the model name and loads the container header template. Filling replaces the model-name placeholder; Kconfig tooltip generation optionally auto-patches container markers.

## Dependencies

It depends on the local `generator` module and container templates.

## Integration Points

`__main__.py` selects `Container` for `rvgen container -n <name>`.

## Risks

Missing templates or an absent model name break generation. Auto-patch mode writes to Kconfig through inherited patch helpers.

## Test/Build Signals

A successful run creates a named container directory and prints Kconfig integration text or applies the marker automatically.
