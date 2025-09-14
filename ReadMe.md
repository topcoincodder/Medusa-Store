Project Overview
FULL WEBSITE CLONE: Developer will recreate the entire Foraged.com website experience including all pages, functionality, and user interactions. This includes but is not limited to:
Homepage with hero sections and featured products
Category/collection pages
Product listing pages with filtering
Product detail pages
Shopping cart and checkout flow
User account management
Search functionality
All navigation and footer elements
Contact/about pages
Any additional pages found on Foraged.com
Design Phase Requirements
MANDATORY: Before any development work begins, the developer must provide:
Complete website audit and documentation:

Full sitemap of all Foraged.com pages
Detailed functionality analysis for each page
User flow documentation
Component inventory and design system analysis
High-fidelity design mockups for ALL pages showing:

Homepage (desktop, tablet, mobile)
Category pages (desktop, tablet, mobile)
Product listing pages (desktop, tablet, mobile)
Product detail pages (desktop, tablet, mobile)
Cart and checkout pages (desktop, tablet, mobile)
User account pages (desktop, tablet, mobile)
Search results pages (desktop, tablet, mobile)
All other identified pages
Interactive prototypes demonstrating:

Complete user shopping journey
Search and filter functionality
Cart and checkout flow
Account registration and management
Mobile navigation and interactions
All major user interactions
Design system documentation:

Color palette matching Foraged.com
Typography scale and font usage
Component library with all UI elements
Spacing, grid system, and layout patterns
Animation and interaction specifications
Design approval process:

Client must approve all designs before development starts
Any design changes after approval may affect timeline and cost
Final designs will serve as the specification for development
Website Structure Requirements
Complete Page Coverage
The following pages must be recreated to match Foraged.com:
src/
├── app/
│ ├── page.tsx // Homepage
│ ├── products/
│ │ ├── page.tsx // Product listing
│ │ ├── [slug]/
│ │ │ └── page.tsx // Product detail
│ │ └── category/
│ │ └── [category]/
│ │ └── page.tsx // Category pages
│ ├── collections/
│ │ └── [slug]/
│ │ └── page.tsx // Collection pages
│ ├── cart/
│ │ └── page.tsx // Shopping cart
│ ├── checkout/
│ │ ├── page.tsx // Checkout flow
│ │ └── success/
│ │ └── page.tsx // Order confirmation
│ ├── account/
│ │ ├── page.tsx // Account dashboard
│ │ ├── orders/
│ │ │ └── page.tsx // Order history
│ │ ├── profile/
│ │ │ └── page.tsx // Profile management
│ │ └── addresses/
│ │ └── page.tsx // Address management
│ ├── search/
│ │ └── page.tsx // Search results
│ ├── about/
│ │ └── page.tsx // About page
│ ├── contact/
│ │ └── page.tsx // Contact page
│ └── [...additional-pages] // Any other pages found

Domain-Driven Architecture
Components must be organized by business domain:
src/
├── domains/
│ ├── product/
│ │ ├── components/
│ │ │ ├── ProductCard/
│ │ │ ├── ProductGrid/
│ │ │ ├── ProductDetail/
│ │ │ ├── ProductGallery/
│ │ │ └── ProductFilters/
│ │ ├── hooks/
│ │ ├── types/
│ │ └── utils/
│ ├── cart/
│ │ ├── components/
│ │ │ ├── CartDrawer/
│ │ │ ├── CartItem/
│ │ │ └── CartSummary/
│ │ ├── hooks/
│ │ └── types/
│ ├── checkout/
│ │ ├── components/
│ │ ├── hooks/
│ │ └── types/
│ ├── customer/
│ │ ├── components/
│ │ ├── hooks/
│ │ └── types/
│ ├── search/
│ │ ├── components/
│ │ ├── hooks/
│ │ └── types/
│ └── cms/
│ ├── components/
│ │ ├── Hero/
│ │ ├── Banner/
│ │ ├── Newsletter/
│ │ └── ContentBlocks/
│ ├── hooks/
│ └── types/
├── shared/
│ ├── components/
│ │ ├── Layout/
│ │ │ ├── Header/
│ │ │ ├── Footer/
│ │ │ └── Navigation/
│ │ ├── UI/
│ │ │ ├── Button/
│ │ │ ├── Input/
│ │ │ ├── Modal/
│ │ │ └── Loading/
│ │ └── SEO/
│ ├── hooks/
│ └── types/

Core Functionality Requirements

1. Homepage Components
   // Homepage must include all Foraged.com elements:
   interface HomepageProps {
   readonly hero: HeroSection;
   readonly featuredProducts: Product[];
   readonly categories: Category[];
   readonly testimonials: Testimonial[];
   readonly newsletter: NewsletterSection;
   readonly aboutSection: AboutSection;
   }

// Required homepage sections:

- Hero banner with call-to-action
- Featured/trending products carousel
- Category showcase grid
- Customer testimonials
- Newsletter signup
- About/story section
- Social media integration

2. Product Listing & Filtering
   interface ProductListingProps {
   readonly products: Product[];
   readonly filters: ProductFilter[];
   readonly sorting: SortOption[];
   readonly pagination: PaginationInfo;
   readonly totalCount: number;
   }

// Required filtering capabilities:

- Category filtering
- Price range filtering
- Availability filtering
- Sort by price, date, popularity
- Search within results
- Grid/list view toggle
- Pagination with load more

3. Product Detail Pages
   interface ProductDetailProps {
   readonly product: Product;
   readonly recommendations: Product[];
   readonly reviews: Review[];
   readonly breadcrumbs: BreadcrumbItem[];
   }

// Required product detail features:

- High-resolution image gallery with zoom
- Product variants (size, weight, etc.)
- Detailed product descriptions
- Nutritional information
- Usage instructions
- Customer reviews and ratings
- Related products
- Recently viewed products
- Add to cart with quantity selection
- Add to wishlist
- Social sharing

4. Shopping Cart & Checkout
   interface CartState {
   readonly items: CartItem[];
   readonly subtotal: Money;
   readonly shipping: Money;
   readonly tax: Money;
   readonly total: Money;
   }

// Required cart functionality:

- Persistent cart across sessions
- Quantity adjustment
- Remove items
- Apply discount codes
- Shipping calculator
- Guest checkout option
- Multiple payment methods
- Order confirmation
- Email notifications

5. User Account Management
   interface CustomerAccount {
   readonly profile: CustomerProfile;
   readonly orders: Order[];
   readonly addresses: Address[];
   readonly wishlist: Product[];
   }

// Required account features:

- Registration and login
- Profile management
- Order history and tracking
- Address book management
- Wishlist functionality
- Password reset
- Email preferences

Type Safety Requirements (Mandatory)

1. Complete Type Coverage
   // All MedusaJS entities must be properly typed
   export interface Product {
   readonly id: ProductId;
   readonly title: string;
   readonly description: string | null;
   readonly handle: string;
   readonly variants: ProductVariant[];
   readonly images: ProductImage[];
   readonly options: ProductOption[];
   readonly tags: ProductTag[];
   readonly collection: ProductCollection | null;
   readonly metadata: Record<string, unknown>;
   }

export interface Customer {
readonly id: CustomerId;
readonly email: string;
readonly first_name: string;
readonly last_name: string;
readonly phone: string | null;
readonly orders: Order[];
readonly shipping_addresses: Address[];
readonly billing_address: Address | null;
}

export interface Order {
readonly id: OrderId;
readonly status: OrderStatus;
readonly items: LineItem[];
readonly shipping_address: Address;
readonly billing_address: Address;
readonly total: Money;
readonly created_at: Date;
}

2. Branded Types for All IDs
   declare const **brand: unique symbol;
   type Brand<T, TBrand> = T & { [**brand]: TBrand };

export type ProductId = Brand<string, 'ProductId'>;
export type VariantId = Brand<string, 'VariantId'>;
export type CustomerId = Brand<string, 'CustomerId'>;
export type OrderId = Brand<string, 'OrderId'>;
export type CartId = Brand<string, 'CartId'>;
export type CategoryId = Brand<string, 'CategoryId'>;

3. Result Pattern for All API Calls
   export type ApiResult<T, E = ApiError> =
   | { success: true; data: T }
   | { success: false; error: E };

// All hooks must return Result types
export const useProducts = (filters: ProductFilters): ApiResult<Product[], ProductError> => {
// Implementation
};

export const useCustomer = (): ApiResult<Customer, AuthError> => {
// Implementation
};

Component Quality Standards (All Mandatory)

1. Container-Presenter Pattern
   Every page and major component must follow this pattern:
   // Container handles all logic and state
   export const ProductListingContainer: React.FC<ProductListingContainerProps> = ({
   categoryId,
   searchQuery,
   }) => {
   const { products, filters, isLoading, error } = useProducts({ categoryId, searchQuery });
   const { cart, addToCart } = useCart();

if (isLoading) return <ProductListingSkeleton />;
if (error) return <ProductListingError error={error} />;

return (
<ProductListingPresenter
      products={products}
      filters={filters}
      onAddToCart={addToCart}
      cartItemCount={cart.items.length}
    />
);
};

// Presenter handles only UI rendering
export const ProductListingPresenter: React.FC<ProductListingPresenterProps> = ({
products,
filters,
onAddToCart,
cartItemCount,
}) => {
return (

<div className="product-listing">
<ProductFilters filters={filters} />
<ProductGrid products={products} onAddToCart={onAddToCart} />
<CartIndicator count={cartItemCount} />
</div>
);
};

2. Self-Documenting Components
   /\*\*

- ProductGrid - Displays products in a responsive grid layout
-
- Replicates the Foraged.com product grid with hover effects,
- quick add functionality, and responsive breakpoints.
-
- @example
- ```tsx

  ```

- <ProductGrid
- products={products}
- onAddToCart={(product) => addToCart(product)}
- layout="4-column"
- />
- ```

  ```

-
- @param products - Array of products to display
- @param onAddToCart - Callback when user adds product to cart
- @param layout - Grid layout configuration
  \*/
  export const ProductGrid: React.FC<ProductGridProps> = ({
  products,
  onAddToCart,
  layout = "4-column",
  }) => {
  // Implementation
  };

MedusaJS v2 Integration Requirements

1. Complete API Coverage Using Starter Template
   // Build upon the medusa2-starter API client structure
   // All MedusaJS v2 endpoints must be properly integrated
   class MedusaApiClient extends StarterApiClient {
   // Products
   async getProducts(params: ProductParams): Promise<ApiResult<Product[]>> { }
   async getProduct(id: ProductId): Promise<ApiResult<Product>> { }

// Cart
async createCart(): Promise<ApiResult<Cart>> { }
async addToCart(cartId: CartId, item: CartItem): Promise<ApiResult<Cart>> { }
async updateCart(cartId: CartId, updates: CartUpdate): Promise<ApiResult<Cart>> { }

// Customer
async createCustomer(data: CustomerData): Promise<ApiResult<Customer>> { }
async loginCustomer(credentials: LoginCredentials): Promise<ApiResult<AuthResult>> { }
async getCustomer(id: CustomerId): Promise<ApiResult<Customer>> { }

// Orders
async createOrder(cartId: CartId): Promise<ApiResult<Order>> { }
async getOrder(id: OrderId): Promise<ApiResult<Order>> { }
async getCustomerOrders(customerId: CustomerId): Promise<ApiResult<Order[]>> { }

// Collections/Categories
async getCollections(): Promise<ApiResult<Collection[]>> { }
async getCollection(id: CollectionId): Promise<ApiResult<Collection>> { }
}

2. Data Transformation Layer
   // Transform all MedusaJS data to internal types
   export const transformMedusaProduct = (raw: any): Product => {
   return {
   id: raw.id as ProductId,
   title: raw.title,
   description: raw.description,
   handle: raw.handle,
   variants: raw.variants.map(transformMedusaVariant),
   images: raw.images.map(transformMedusaImage),
   options: raw.options.map(transformMedusaOption),
   tags: raw.tags.map(transformMedusaTag),
   collection: raw.collection ? transformMedusaCollection(raw.collection) : null,
   metadata: raw.metadata ?? {},
   } as const;
   };

Testing Requirements (All Mandatory)

1.  Component Testing Coverage
    Unit tests for all components (minimum 80% coverage)
    Integration tests for all user flows
    E2E tests for critical paths (homepage → product → cart → checkout)
    describe('ProductDetail', () => {
    it('matches Foraged.com product detail functionality', () => {
    const mockProduct = createMockProduct();

        render(<ProductDetail product={mockProduct} />);

        // Test all Foraged.com features
        expect(screen.getByRole('img', { name: /main product image/i })).toBeInTheDocument();
        expect(screen.getByRole('button', { name: /add to cart/i })).toBeInTheDocument();
        expect(screen.getByText(/product description/i)).toBeInTheDocument();
        // ... all other features

    });
    });

2.  User Flow Testing
    // E2E tests for complete shopping journey
    describe('Complete Shopping Flow', () => {
    it('allows user to browse, select, and purchase products', async () => {
    // Homepage → Category → Product → Cart → Checkout → Confirmation
    await page.goto('/');
    await page.click('[data-testid="category-link"]');
    await page.click('[data-testid="product-card"]');
    await page.click('[data-testid="add-to-cart"]');
    await page.click('[data-testid="cart-icon"]');
    await page.click('[data-testid="checkout-button"]');
    // ... complete flow testing
    });
    });

Performance Requirements (All Mandatory)

1. Core Web Vitals
   Largest Contentful Paint (LCP): < 2.5s
   First Input Delay (FID): < 100ms
   Cumulative Layout Shift (CLS): < 0.1
   Lighthouse Performance Score: > 90
2. Optimization Requirements
   // Image optimization
   <Image
     src={product.image.url}
     alt={product.image.alt}
     width={800}
     height={600}
     priority={isAboveFold}
     placeholder="blur"
     sizes="(max-width: 768px) 100vw, 50vw"
   />

// Code splitting
const ProductDetail = dynamic(() => import('./ProductDetail'), {
loading: () => <ProductDetailSkeleton />,
ssr: true,
});

// API optimization
const { data: products } = useSWR(
['products', filters],
() => api.getProducts(filters),
{ revalidateOnFocus: false }
);

Deliverables & Timeline
Phase 1: Analysis & Design
[ ] Complete Foraged.com audit and documentation
[ ] High-fidelity mockups for all pages (desktop, tablet, mobile)
[ ] Interactive prototypes for all user flows
[ ] Design system documentation
[ ] Component architecture plan
[ ] TypeScript type definitions for all domains
Phase 2: Core Infrastructure
[ ] Fork and setup MedusaJS v2 starter template from lambda-curry/medusa2-starter
[ ] Verify backend and frontend integration using starter template
[ ] Document any starter template modifications required for Foraged.com features
[ ] Project setup with Next.js, TypeScript, Tailwind (extending starter)
[ ] Enhanced MedusaJS v2 integration and API client
[ ] Shared components and design system
[ ] Authentication system (building on starter auth)
[ ] State management setup
Phase 3: Homepage & Navigation
[ ] Homepage with all sections matching Foraged.com
[ ] Main navigation header
[ ] Footer with all links and functionality
[ ] Search functionality
[ ] Mobile navigation menu
Phase 4: Product Pages
[ ] Product listing pages with filtering
[ ] Product detail pages matching Foraged.com
[ ] Product search and filtering
[ ] Category/collection pages
[ ] Product recommendations
Phase 5: Cart & Checkout
[ ] Shopping cart functionality
[ ] Checkout flow (guest and registered)
[ ] Payment integration
[ ] Order confirmation
[ ] Email notifications
Phase 6: Account Management
[ ] User registration and login
[ ] Account dashboard
[ ] Order history and tracking
[ ] Address management
[ ] Profile management
Phase 7: Testing & Polish
[ ] Complete testing suite (unit, integration, E2E)
[ ] Performance optimization
[ ] Cross-browser testing
[ ] Mobile device testing
[ ] Accessibility compliance
[ ] Final bug fixes and polish
Contract Terms
Acceptance Criteria
Starter Template: Must be built upon the specified lambda-curry/medusa2-starter foundation
MedusaJS v2 Compatibility: Full compatibility with MedusaJS v2 architecture and APIs
Visual Accuracy: All pages must match Foraged.com design and functionality exactly
Performance: Must meet all Core Web Vitals requirements
Type Safety: Zero TypeScript compilation errors
Testing: Minimum 80% test coverage for all critical paths
Accessibility: WCAG 2.1 AA compliance
Mobile: Perfect responsive behavior on all devices
