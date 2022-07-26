# Clients
```
GET /api/v1/clients?active=[yes|no]
```
Returns an Array of client objects. Defaults to `active=yes`

```
GET /api/v1/clients/[id]
```
> Depreciated

```
GET /api/v1/clients/:clientId/items?invoiced=[yes|no]
```
Returns array of clients items. Defaults to `invoiced=yes`

```
GET /api/v1/clients/:clientId/invoices
```

```
POST /api/v1/clients
```

```
PATCH /api/v1/clients
```