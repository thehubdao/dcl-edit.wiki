This is a list of all events, their purpose, their publishers, and their subscribers

## SelectionChangedEvent
This event triggers, when a selected entity was changed in some way. It's located in 

### Publishers
* **ChangeEntityName** Command after doing/undoing name change
* **ChangeIsExposed** Command after doing/undoing exposed state change
* **ChangeProperty** Command after doing/undoing a property change
* **ChangeSelection** Command after doing/undoing a selection change
* **UpdatePropertiesFromUiSystem** when exposing an entity fails
* **UpdatePropertiesFromUiSystem** when changing a floating property

### Subscribers
* **GizmoVisuals** to update the Gizmos position/rotation
* **MainScreenVisuals** to update the Entities in the main scene view
* **UiInspectorVisuals** to update the inspector

## HierarchyChangedEvent
This event triggers, when the Hierarchy of the scene changes. 
### Publishers
none
### Subscribers
This event triggers, when the Hierarchy of the scene changes. 
* **MainSceneVisuals** to update the Entities in the main scene view

